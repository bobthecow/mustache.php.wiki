In Mustache.php, a variable is considered "callable" if the variable is:

 1. an anonymous function.
 2. an object and the name of a public function, e.g. `array($someObject, 'methodName')`.
 3. a class name and the name of a public static function, e.g. `array('SomeClass', 'methodName')`.
 4. an instance of a class which implements `__invoke` (PHP 5.4+).