Dot Notation
============

Dot notation is a shortcut syntax for quickly accessing methods or properties of variables.

Given the following context:

```php
<?php
array(
    'foo' => array(
        'bar' => array(
            'baz' => 'qux',
        ),
    ),
);
```

You can use dot notation to access the attributes of a variable:

```html+jinja
{{foo.bar.baz}}
```

Which will render as "qux".

This can be thought of as (approximately) equivalent to the following nested sections:

```html+jinja
{{#foo}}{{#bar}}{{baz}}{{/bar}}{{/foo}}
```

Note that it is only _approximately_ equivalent, as the rules for [[variable resolution]] differ somewhat between the
two examples.