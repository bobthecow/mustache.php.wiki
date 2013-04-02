By default, `Mustache_Engine::loadTemplate` and `Mustache_Engine::render` calls accept your template passed as a string. For example:

```php
<?php

$m = new Mustache_Engine;

$m->render('Hello, {{ planet }}!', array('planet' => 'world')); // Hello, world!
```

You could load your template from the filesystem with a `file_get_contents` call, or load it from a database, or code it directly in your source as a string. While this is okay for trivial templates, it gets old really fast. To allow more advanced template lookups, Mustache supports template loaders.

The most common template loader is the Filesystem Loader. To load your Mustache template from the `views` directory of your project, you would add a Filesystem Loader and point it at the appropriate directory.

```php
<?php

$m = new Mustache_Engine(array(
    'loader' => new Mustache_Loader_FilesystemLoader(dirname(__FILE__) . '/views'),
));

// loads template from `views/hello_world.mustache` and renders it.
$m->render('hello_world', array('planet' => 'world'));
```


## Partials loading

The most naïve partials loading is done with an Array Loader:

```php
<?php

$m = new Mustache_Engine(array(
    'partials' => array(
        'foo' => 'This is {{ foo }}',
        'bar' => 'Foo is not {{ bar }}',
    )
));

// loads the partial from our partials array:
$m->render('{{> foo }} ... {{> bar }}', array('foo' => 'FOO', 'bar' => 'BAR'));
```

Like the String Loader used for normal templates, passing a partials array can get old really fast in all but the most trivial use cases.

If you supply a template loader to Mustache Engine, it will find partials using the same loader:

```php
<?php

$m = new Mustache_Engine(array(
    'loader' => Mustache_Loader_FilesystemLoader(dirname(__FILE__).'/views'),
));

// `{{> foo }}` would look for a partial in `views/foo.mustache`
```

But partials aren't always in the same directory as first-class templates. A common project folder structure looks something like this:

    project/
      views/
        foo.mustache
        partials/
          bar.mustache
          baz.mustache

Because our partials are in a `views` subdirectory, we have two options. We could either refer them as partials when we use them:

```html+jinja
{{> partials/bar }}
```

... or we could add a second Filesystem Loader specifically for the partials:

```php
<?php

$m = new Mustache_Engine(array(
    'loader'          => new Mustache_Loader_FilesystemLoader(dirname(__FILE__) . '/views'),
    'partials_loader' => new Mustache_Loader_FilesystemLoader(dirname(__FILE__) . '/views/partials'),
));
```

```html+jinja
{{> bar }}
```


## Available loaders

 * [Array Loader](https://github.com/bobthecow/mustache.php/blob/master/src/Mustache/Loader/ArrayLoader.php) — ...

 * [Cascading Loader](https://github.com/bobthecow/mustache.php/blob/master/src/Mustache/Loader/CascadingLoader.php) — ...

 * [Filesystem Loader](https://github.com/bobthecow/mustache.php/blob/master/src/Mustache/Loader/FilesystemLoader.php) — ...

 * [Inline Loader](https://github.com/bobthecow/mustache.php/blob/master/src/Mustache/Loader/InlineLoader.php) — ...

 * [String Loader](https://github.com/bobthecow/mustache.php/blob/master/src/Mustache/Loader/StringLoader.php) — ...


## Advanced use

While the default Loader classes are great for almost every use case, you can create your own Mustache Loader that gets your template from *anywhere*. Just implement [the `Mustache_Loader` interface](https://github.com/bobthecow/mustache.php/blob/master/src/Mustache/Loader.php) and pass your custom loader to the `Mustache_Engine`.

This is an ideal place to hook in your project or framework's template loading logic. For example, the BobthecowMustacheBundle for Symfony [uses a Symfony-compatible template loader](https://github.com/bobthecow/BobthecowMustacheBundle/blob/master/Loader/FilesystemLoader.php).