Dynamic names let a tag name be resolved from the current context. They are primarily useful for dynamic partials: choosing which partial to render based on the data being rendered.

```html+jinja
{{> *template }}
```

If `template` resolves to `article`, this behaves like:

```html+jinja
{{> article }}
```

The leading `*` is the dynamic name operator. It is not part of the context key, so `{{> *template }}` resolves `template`, not `*template`.

## Dynamic partials

**Template:**

```html+jinja
{{> *partial }}
```

**Data:**

```php
<?php
[
    'partial' => 'message',
    'name' => 'World',
];
```

**Partials:**

```php
<?php
[
    'message' => 'Hello, {{ name }}!',
];
```

**Output:**

```text
Hello, World!
```

Dynamic names are enabled by default. To disable them, set the `dynamic_names` option to false:

```php
<?php

$mustache = new \Mustache\Engine([
    'dynamic_names' => false,
]);
```

## Polymorphic data

Dynamic partials are most useful when one list contains different kinds of items which should be rendered by different partials.

**Data:**

```php
<?php
[
    'items' => [
        [
            'template' => 'text',
            'content' => 'Hello, world!',
        ],
        [
            'template' => 'image',
            'url' => 'https://example.com/foo.jpg',
        ],
    ],
];
```

**Template:**

```html+jinja
{{# items }}
  {{> *template }}
{{/ items }}
```

**Partials:**

```html+jinja
{{! text.mustache }}
<p>{{ content }}</p>

{{! image.mustache }}
<img src="{{ url }}">
```

This keeps the branching out of the template. Each variant can be represented by data plus a partial, rather than by adding another condition to every template that renders the list. Without dynamic names, the main template often grows into a set of type checks:

```html+jinja
{{# items }}
  {{# content }}
    {{> text }}
  {{/ content }}
  {{# url }}
    {{> image }}
  {{/ url }}
{{/ items }}
```

The context key does not need to be named `template`. For example, if your data already has GraphQL-style `__typename` fields, you can use those values as partial names:

```html+jinja
{{# blocks }}
  {{> *__typename }}
{{/ blocks }}
```

## Dotted names

Dynamic names can use [[dot notation]]:

```html+jinja
{{> *component.template }}
```

The dotted name is resolved completely before Mustache loads the partial. This does not push a new frame onto the context stack. The partial renders in the same context where the dynamic partial tag appeared.

**Template:**

```html+jinja
{{> *component.template }}
```

**Data:**

```php
<?php
[
    'title' => 'Hello',
    'component' => [
        'template' => 'heading',
    ],
];
```

**Partials:**

```php
<?php
[
    'heading' => '<h1>{{ title }}</h1>',
];
```

**Output:**

```html
<h1>Hello</h1>
```

## Template inheritance

When [[template inheritance|Inheritance]] is enabled, parent tags can use dynamic names as well:

```html+jinja
{{< *layout }}
  {{$ content }}
    <p>{{ body }}</p>
  {{/ content }}
{{/ *layout }}
```

The closing parent tag uses the same dynamic name as the opening parent tag.

## Missing values

If the dynamic name lookup misses, nothing is rendered:

```html+jinja
{{> *missing }}
```

If the lookup succeeds but the resolved partial is not found, nothing is rendered.

## Limitations

Dynamic names are supported for partial tags and parent tags. They are not general-purpose variable or section dereferencing.

Dynamic names are resolved once. If `template` resolves to `article`, the `article` partial is rendered — even if the data also has an `article` key that points elsewhere. Mustache will not chase a chain like `template` -> `article` -> `content`.

## Further reading

 * [Dynamic names optional spec](https://github.com/mustache/spec/blob/master/specs/~dynamic-names.yml)
 * [mustache/spec#49: early dynamic partials proposal](https://github.com/mustache/spec/issues/49)
 * [mustache/spec#54: Dynamic Partials and Partial Collections through Coercion](https://github.com/mustache/spec/issues/54)
 * [mustache/spec#134: Adding dynamic partials](https://github.com/mustache/spec/pull/134)
 * [mustache/spec#148: clearer documentation for dynamic names](https://github.com/mustache/spec/issues/148)
