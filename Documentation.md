Welcome to ngPhCompile docs!
### Table of contents
* [Installation](https://github.com/krzksz/ngPhCompile/wiki/Documentation#installation-via-composer)

## Installation via Composer
The recommended way to install ngPhCompile is by using [Composer](https://getcomposer.org/).
```
composer require krzksz/ng-phcompile
```
After installing the only thing you need to do is to include Composer's autoloader and you're ready to go!
```php
require 'vendor/autoload.php';
$phCompile = new PhCompile\PhCompile();
```
