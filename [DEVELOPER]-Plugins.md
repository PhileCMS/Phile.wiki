The new plugin concept of Phile is a little bit different to pico, but also easy to understand. A lot of logic follows the concept **convention over configuration**, so please read the following list of conventions.

## Plugins since version 1.0.0

* Your Plugin requires it's own vendor folder and package folder under the `plugins/` folder
  * The name of the vendor folder must be lowercase like `mycompany`
  * The name of the package folder must be lowerCamelCase like `myCoolPlugin`
* The class name of your plugin is `Plugin` but it lives in an own namespace like `Phile\Plugin\Mycompany\MyCoolPlugin`
* a new feature: all classes within this namespace will be autoloaded, you only have to put your classes into the subfolder `Classes`
* Within your plugin folder you need at least two files:
  1. `config.php` this file must return an array.
  2. `Classes\Plugin.php` this file contains your `Plugin` class which must **extend** the `\Phile\Plugin\AbstractPlugin` class. It also should implement the `\Phile\Gateway\EventObserverInterface` to register and receive the core events. 
* here is an example plugin class file:

```php
<?php
namespace Phile\Plugin\Mycompany\MyCoolPlugin;

class Plugin extends \Phile\Plugin\AbstractPlugin implements \Phile\Gateway\EventObserverInterface {}
```

For an example of all these conventions, take a look at the [example plugin](https://github.com/PhileCMS/Phile/tree/release/1.0.0/plugins/phile/demoPlugin)

### composer.json

We recommend to create a `composer.json` file for each plugin. we have created a composer installer for plugins, which make it easy to install plugins in the correct folder by a single line of code:

```bash
composer require mycompany/my-cool-plugin:dev-master
```

here is an example `composer.json` file which must be located in the root of your repository, if you add a `composer.json` file to your repository please also add your repository to [Packagist.org](https://packagist.org/)

```json
{
    "name": "mycompany/my-cool-plugin", // will result in install path: plugins/mycompany/myCoolPlugin
    "type": "phile-plugin", // this type is important
    "version": "1.0.0",
    "license": "MIT",
    "description": "a short description of your plugin", // add a short description here
    "homepage": "http://philecms.com", // feel free to add your homepage or repo url
    "keywords": ["cms", "phile", "myTag"], // please use the tags "cms" and "phile" for each plugin and add your own
    "authors": [
        {
            "name": "Dave Developer",
            "email": "dave@example.com",
            "homepage": "http://example.com/",
            "role": "Developer"
        }
    ],
    "require": {
        // feel free to add more requirements for your plugin here
        "phile-cms/phile": "1.0.0", // version 1.0.0 of phile cms is required
        "phile-cms/plugin-installer-plugin": "1.0.0" // version 1.0.0 of the composer plugin installer is required
    }
}
```

## Plugins before version 1.0.0

* Your Plugin need an own folder under the `plugins/` folder
* The name of the folder is the name of your class, but first character has to be lowercase!
* The class name of your plugin is the name your plugin folder, but first character has to be uppercase!
* Within your plugin folder you need at least one file with the name `plugin.php`
* Within your plugin folder you can add a file with the name `config.php`, this file must return an array.
* Your plugin class must **extend** the `\Phile\Plugin\AbstractPlugin` class.

For an example of all these conventions, take a look at the [example plugin](https://github.com/PhileCMS/Phile/tree/0.9.2/plugins/phileDemoPlugin)