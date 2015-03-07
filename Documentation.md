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
## Usage
To compile your templates you are going to use two main classes: `PhCompile\PhCompile`, which holds important data like configuration and registered directives, and `PhCompile\Template\Template`, which is an abstract representation of your template. Below you can see a simple example of HTML compiling:
```php
require 'vendor/autoload.php';
$phCompile = new PhCompile\PhCompile();
$template = new PhCompile\Template\Template($phCompile);
$template->loadHTML('template.html');
$template->setScope(new \PhCompile\Scope(json_decode(file_get_contents('data.json'), true)));
echo $template->compile();
```
### Loading templates
`PhCompile\Template\Template::loadHTML`: Loads HTML from file.

`PhCompile\Template\Template::setHTML`: Loads HTML from string.
```php
require 'vendor/autoload.php';
$phCompile = new PhCompile\PhCompile();
$template = new PhCompile\Template\Template($phCompile);
$template->loadHTML('template.html');
$template->setHTML('<span ng-bind="foo"></span>');
```