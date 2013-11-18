#### Requirements

To run Phile requires PHP 5.3.0+. If you're running Apache, _mod_rewrite_ must be enabled.

#### Installation - Method One: the easy way

* Extract the latest version of Phile
* Upload all the files to your server (via FTP or some other deployment)

You can override the default Phile settings (and add your own custom settings) by editing config.php in the root Phile directory. The `config.php` file lists all of the settings and their defaults. To override a setting simply uncomment it in `config.php` and set your custom value.

#### Installation - Method Two: the nerd way
1. Install composer
```
curl -s https://getcomposer.org/installer | php
```

2. Go to your htdocs directory and download the PhileCMS base distribution with all the dependencies:
```
cd /your/htdocs/
php /path/to/composer.phar create-project phile-cms/phile
```

3. Set up a virtual host inside your apache.conf, and then restart apache:
```
NameVirtualHost *:80 # if needed

<VirtualHost *:80>
    DocumentRoot "/your/htdocs/"
    ServerName phile.demo
</VirtualHost>
```

4. Add an entry to `/etc/hosts`:
```
127.0.0.1 phile.demo
```