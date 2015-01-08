#### Requirements

To run Phile requires PHP 5.3.0+. If you're running Apache, *mod\_rewrite* must be enabled.

#### Installation

Install [composer](https://getcomposer.org/doc/00-intro.md#system-requirements).

[Download](https://github.com/PhileCMS/Phile/archive/master.zip) or clone (`git clone https://github.com/PhileCMS/Phile`) the PhileCMS base distribution and then run `composer install --no-dev ` in the root directory (the root has the `composer.json` file).

Make sure you have the proper [folder permissions](https://github.com/PhileCMS/Phile/wiki/%5BHOW-TO%5D-Installation#permissions).

##### Virtual Host Setup

Set up a virtual host inside your `apache.conf`, and then restart apache:

```apache
NameVirtualHost *:80 # if needed

<VirtualHost *:80>
    DocumentRoot "/your/htdocs/"
    ServerName phile.demo
</VirtualHost>
```

Add an entry to `/etc/hosts`:

```shell
127.0.0.1 phile.demo
```

#### EncryptionKey

You must set the [encryptionKey](https://github.com/PhileCMS/Phile/blob/master/config.php#L8) value in the config to a non-empty string. There is a [generator.php](https://github.com/PhileCMS/Phile/blob/master/generator.php) file that, when run, will generate a random string for you.

#### Permissions

Make sure you have full privileges on the cache folders.

Own the `content` folder

```shell
chmod 777 content
```

Own the `temp/cache` folder

```shell
chmod 777 temp/cache
```

Own the `lib/cache` folder

```shell
chmod 777 lib/cache
```

The temp/cache is needed for the [philePhpFastCache](https://github.com/PhileCMS/Phile/tree/master/plugins/phile/phpFastCache). The lib/cache is needed for [phileTemplateTwig](https://github.com/PhileCMS/Phile/tree/master/plugins/phile/templateTwig).

#### Development

You can turn [debug to true](https://github.com/PhileCMS/Phile/blob/master/plugins/phile/templateTwig/config.php#L6) when building a theme. It exposes the [dump()](http://twig.sensiolabs.org/doc/functions/dump.html) function in Twig.

#### Production

Keep the [philePhpFastCache plugin](https://github.com/PhileCMS/Phile/blob/master/default_config.php#L24) enabled. This caches page requests, which will decrease server load immensely.

Make sure you turn the [Twig cache](https://github.com/PhileCMS/Phile/blob/master/plugins/phile/templateTwig/config.php#L4) on during production. This will greatly increase the speed of your site.

Lastly, be sure to run `composer dump-autoload --optimize` so that composer can serve the optimized version of the autoloader. There is speculation that this could increase the performance of your site by ~20%.