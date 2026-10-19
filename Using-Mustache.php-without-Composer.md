# Using Mustache.php without Composer

Mustache.php works fine without Composer. There are no runtime package dependencies to install. Composer handles downloading the library and autoloading its PHP classes, and you can handle both yourself.

> [!NOTE]
> These examples are for Mustache.php v3.x.

Download a source archive from the [releases page](https://github.com/bobthecow/mustache.php/releases) and extract it somewhere in your project. For example, you could put it in `lib/mustache`. The examples below use that path, but you can adjust it to match your project.

```text
your-project/
├── index.php
└── lib/
    └── mustache/
        ├── LICENSE
        └── src/
            ├── Engine.php
            └── ...
```

Then add this to `index.php`:

```php
<?php

spl_autoload_register(function ($class) {
    $prefix = 'Mustache\\';
    $baseDir = __DIR__ . '/lib/mustache/src/';

    if (strncmp($class, $prefix, strlen($prefix)) !== 0) {
        return;
    }

    $relativeClass = substr($class, strlen($prefix));
    $file = $baseDir . str_replace('\\', '/', $relativeClass) . '.php';

    if (is_file($file)) {
        require $file;
    }
});

$mustache = new \Mustache\Engine(['entity_flags' => ENT_QUOTES]);
echo $mustache->render('Hello, {{planet}}!', ['planet' => 'World']);
```

Run `php index.php` and you should see:

```text
Hello, World!
```

> [!NOTE]
> This follows the [PSR-4 autoloader example](https://www.php-fig.org/psr/psr-4/examples/). If your application already has a PSR-4 autoloader, register the `Mustache\` namespace with the path to Mustache’s `src/` directory.

The autoloader translates class names into file paths: `Mustache\Engine` becomes `src/Engine.php`, `Mustache\Loader\FilesystemLoader` becomes `src/Loader/FilesystemLoader.php`, and so on. PHP calls it whenever it needs a class that hasn't been loaded yet. Classes outside the `Mustache` namespace are left for other autoloaders to handle.

In an existing application, put the autoloader registration in your bootstrap code so it runs once before you use Mustache. Adjust `$baseDir` to match where you've put the library; `__DIR__` refers to the directory containing that PHP file.

Once the autoloader is registered, the rest of the [Mustache.php documentation](https://github.com/bobthecow/mustache.php/wiki) applies as usual.