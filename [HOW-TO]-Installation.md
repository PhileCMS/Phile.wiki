# Installation

## Requirements

* PHP 7.1.0+
* a web server (if Apache then with `mod_rewrite` enabled)

## Download the Files

### Download from https://philecms.github.io/

Download and extract the the latest version from <https://philecms.github.io/>.

### Download via composer

Install [PHP](http://php.net/manual/en/install.php) and then [composer](https://getcomposer.org/doc/00-intro.md#system-requirements). Then create a new Phile project:

```
composer create-project --no-dev phile-cms/phile
```

### Download for Developers

Clone the repository and install the required libraries by running in the root directory (the root has the `composer.json` file):

```shell
git clone https://github.com/PhileCMS/Phile phile
cd phile
composer install
```


## Put the Files on the Web-Server

Upload the Phile folder to your web-server. If you open the URL of that folder in your web browser you should see Phile's setup page.

If you upload the folder content separately don't miss the `.htaccess` file. It's placed the root-directory and might be invisible on systems like Linux or Mac OS X.

Phile can also run locally using PHP's build in web-server. In the Phile root directory:

```shell
php -S localhost:8080
```

to start Phile at <http://localhost:8080/>.


## Post Installation

### EncryptionKey

You must set the encryption key value in the `config.php` to a non-empty string. Follow the instruction on screen when you first visit your Phile installation. Make sure to backup this key (or even better your whole `config.php`) file.

### Permissions

If you run into problems make sure you have full access privileges on the content, html caching and template caching folders:

```shell
chmod 777 content lib/cache lib/datastorage
```

The `lib/cache` is needed for the [philePhpFastCache](https://github.com/PhileCMS/Phile/tree/master/plugins/phile/phpFastCache) and [phileTemplateTwig](https://github.com/PhileCMS/Phile/tree/master/plugins/phile/templateTwig).


## Development

You can turn [debug to **true**](https://github.com/PhileCMS/Phile/blob/master/plugins/phile/templateTwig/config.php#L7) when building a theme. It exposes the [`dump()`](http://twig.sensiolabs.org/doc/functions/dump.html) function in Twig.

If you want to contribute to the development of Phile, you can install the additional libraries required for documentation with composer, from the root directory of your phile instance:

    composer install


## Production

Keep the [philePhpFastCache plugin](https://github.com/PhileCMS/Phile/blob/master/default_config.php#L98) enabled. This caches page requests, which will decrease server load immensely.

Make sure you turn the [Twig cache](https://github.com/PhileCMS/Phile/blob/master/plugins/phile/templateTwig/config.php#L5) on during production. This will greatly increase the speed of your site.

Lastly, be sure to run `composer dump-autoload --optimize` so that composer can serve the optimized version of the autoloader. There is speculation that this could increase the performance of your site by ~20%.

## Additional Setup and Configuration

### Specialized Setup for…

- [Install Phile on CentOS 7](https://github.com/PhileCMS/Phile/wiki/%5BHOW-TO%5D-Satisfy-installation-requirements.-CentOS-7-example)

### Setup a Virtual Host in apache

Set up a virtual host inside your `apache.conf`, and then restart apache:

```apache
NameVirtualHost *:80 # if needed

<VirtualHost *:80>
    DocumentRoot "/your/htdocs/phile"
    ServerName phile.demo
</VirtualHost>
```

Add an entry to `/etc/hosts`:

```shell
# phile CMS on local server
127.0.0.1   phile.demo
```
