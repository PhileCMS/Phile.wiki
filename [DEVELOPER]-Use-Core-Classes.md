## Use Core Classes ##

###  Send a Response ###

Use the `Phile\Core\Response` class to send an answer to the browser. For example:

```php
// sends 'Hello World' to the browser
$response = new Response;
$response->setBody('Hello World')->send(); 
```

### Access the Session ###

`Phile\Core\Session` allows easy access to the Session environment. For example

```php
// set a session variable
Session::set('isLoggedIn', true);

// read a session variable
$lastVisitedPage = Session::get('lastVisitedPage');
```