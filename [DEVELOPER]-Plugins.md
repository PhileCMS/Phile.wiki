## Plugins since version 1.0.0 ##

### Primer ###

The new plugin concept of Phile is a little bit different to pico, but also easy to understand. A lot of logic follows the concept **[convention over configuration](http://en.wikipedia.org/wiki/Convention_over_configuration)**, so please read the following list of conventions.

For another example of all these conventions, take a look at the [example plugin](https://github.com/PhileCMS/Phile/tree/master/plugins/mycompany/demoPlugin).

### Basic Folder Setup

```
plugins/               // Phile's plugin-folder
  mycompany/           // [1]
    myCoolPlugin/      // [2]
      Classes/
        Plugin.php     // [3]
      config.php       // [4]
```

* Your Plugin requires its own vendor and package folder under the `plugins/` folder:
	* [1] The name of the vendor folder must be lowercase like `mycompany`
	* [2] The name of the package folder must be lowerCamelCase like `myCoolPlugin`

* Within your plugin folder you need at least two files:
	* [3] `Classes\Plugin.php` this file contains your `Plugin` class (see below)
	* [4] `config.php` this file must return an array.

### [3] Plugin Class

Here's a barebone `Plugin.php`:

```php
<?php
namespace Phile\Plugin\Mycompany\MyCoolPlugin;

class Plugin extends \Phile\Plugin\AbstractPlugin { }
```

The filename is always `Plugin.php` and the class name `Plugin`. The class must extend  `\Phile\Plugin\AbstractPlugin`.

Every plugin lives in its own namespace `Phile\Plugin\<vendor>\<package>`:

* The namespace always starts with `Phile\Plugin`
* The namespace ending must match the folder setup:
	* `<vendor>` in lowercase must be the vendor folder `[1]`
	* `<package>` in lowerCamelCase must be the package folder `[2]`

So in this case `Phile\Plugin\Mycompany\MyCoolPlugin`. Every additional class within this namespace and placed into `Classes/` is autoloaded.

[Read on how to use events](https://github.com/PhileCMS/Phile/wiki/%5BDEVELOPER%5D-Event-System).

## Plugins before version 1.0.0

* Your Plugin need an own folder under the `plugins/` folder
* The name of the folder is the name of your class, but first character has to be lowercase!
* The class name of your plugin is the name your plugin folder, but first character has to be uppercase!
* Within your plugin folder you need at least one file with the name `plugin.php`
* Within your plugin folder you can add a file with the name `config.php`, this file must return an array.
* Your plugin class must **extend** the `\Phile\Plugin\AbstractPlugin` class.

For an example of all these conventions, take a look at the [example plugin](https://github.com/PhileCMS/Phile/tree/0.9.2/plugins/phileDemoPlugin)