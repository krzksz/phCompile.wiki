Welcome to ngPhCompile docs!
### Table of contents
* [Installation](https://github.com/krzksz/phCompile/wiki#installation-via-composer)
* [Usage](https://github.com/krzksz/ngPhCompile/wiki#usage)
  * [Loading templates](https://github.com/krzksz/ngPhCompile/wiki#loading-templates) 
  * [Scope data](https://github.com/krzksz/ngPhCompile/wiki#scope-data) 
* [Configuration](https://github.com/krzksz/ngPhCompile/wiki#configuration)
* [Custom Directives](https://github.com/krzksz/phCompile/wiki#adding-custom-directives)
* [Client Side](https://github.com/krzksz/phCompile/wiki#client-side-changes-reverting)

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
### Scope data
ngPhCompile tries to mimic AngularJS $scope which is represented by `PhCompile/Scope` class. It's main feature is access unification which lets you get nested data using both PHP and JS style which means that
`foo.bar` and `foo['bar']` or `foo["bar"]` will return the same value located under `bar` key corresponding to `foo` key inside main `PhCompile/Scope` array, those strings are called _access strings_.
`PhCompile/Scope::setData` Sets new data inside scope.
`PhCompile/Scope::getData` Returns data corresponding to access string.
```php
$scope = new PhCompile\Scope();
$scope->setData(array(
    'foo' => array(
        'bar' => 'baz'
    )
);
$scope->getData('foo.bar') === $scope->getData('foo["bar"]') === 'baz';
```
When loading scope data from JSON remember to make `json_decode` return associative array by setting second parameter to true!
```php
$scope = new PhCompile\Scope();
$scope->setData(json_decode(file_get_contents('data.json'), true));
```
## Configuration
Configuration is stored inside `PhCompile\PhCompile` object as `PhCompile\Scope` object. Existing config keys are getting overwritten with new values upon insert.
`PhCompile\PhCompile:setConfig` Sets new config.

`PhCompile\PhCompile:getConfig` Returns config corresponding to access string.
```php
require 'vendor/autoload.php';
$phCompile = new PhCompile\PhCompile();
$phCompile->setConfig(array(
        'custom.key' => 'custom.value'
    )
);
```
Default configuration stands as follows:
```php
array(
    'compile' => array(
        /**
         * Class used to tag server side compiled elements.
         */
        'class' => 'ng-phcompile',
        /**
         * Attribute used to tag server side compiled expressions.
         */
        'attr' => 'ng-phcompile'
    ),
    'directive' => array(
        /**
         * Tells if PhCompile should add default directives on construct.
         */
        'defaults'  =>  true
    )
);
```
You can of course access and overwrite this configuration however you want:
```php
$phCompile->setConfig(
    array(
        'compile' => array('class' => 'custom-class')
    )
);
echo $phCompile->getConfig('compile.class'); // Outputs "custom-class"
echo $phCompile->getConfig('compile["class"]'); // Also outputs "custom-class"
echo $phCompile->getConfig('compile.attr'); // Outputs "ng-phcompile"
echo $phCompile->getConfig('compile["attr"]'); // Also outputs "ng-phcompile"
```
It is also possible to pass configuration to `PhCompile\PhCompile::__construct`.
```php
$phCompile = new PhCompile\PhCompile(
    array(
        'directive' => array('defaults' => false)
    )
);
```
**Note that if you don't want PhCompile to add default directives you have to tell on construction just like in example above.**

## Adding Custom Directives
Adding custom directives is as simple as extending `PhCompile\Template\Directive\Directive` and adding it to `PhCompile\PhCompile`, e.g.:
```php
namespace Custom;

use PhCompile\PhCompile,
    PhCompile\Scope,
    PhCompile\Template\Directive\Directive;

class NgCustom extends Directive{

    public function __construct(PhCompile $phCompile)
    {
        /**
         * Call parent constructor(required).
         */
        parent::__construct($phCompile);
        /**
         * Set directive name(required).
         */
        $this->setName('ng-repeat');
        /**
         * Set directive restrict(optional, default: 'AEC').
         */
        $this->setRestrict('A');
        /**
         * Set directive priority(optional, default: 0).
         */
        $this->setPriority(1234);
    }

    public function compile(\DOMElement $domElement, Scope $scope)
    {
        // Do whatever you want with given DOM element and Scope data.
    }
}```
```php
$phCompile = new PhCompile\PhCompile();
$phCompile->addDirective(new Custom\NgCustom($phCmpile));
```
You can also check out default directives that come along with PhCompile inside `PhCompile\Template\Directive` directory for more information.

Another thing to remember when creating custom directives is that it has to be possible to revert all of the changes in HTML made by PhCompile in JavaScript on the client side. To achieve that we use following convention:
1. Add `directive.class` class read from configuration to every element that should be removed by JavaScript.
2. Add `directive.attr` attribute read from configuration to every element which should be replaced with attribute's value.

## Client Side Changes Reverting
All of the changes made inside HTML templates during compile process have to be reverted on the client side.
This process is quite simple and require following steps:

1. Remove `ng-app` from your HTML so `AngularJS` won't fire automatically.
2. Add `phCompil.min.js` script to your HTML.
3. Run:
```js
phCompile.revert();
angular.bootstrap(document, ['myApp']);
```
You can also pass custom class and/or attribute name to `phCompile.revert` if you changed them on the server side.
```js
phCompile.revert('custom-class`, 'custom-attribute');
```