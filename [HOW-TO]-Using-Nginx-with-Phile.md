### Using Phile from root

Use this if you plan to host Phile from http://yourdomain.com/ or the root of a subdomain.

An example Nginx config:
```
  location / {
    try_files $uri $uri/ /index.php$args;
  }
```


### Using Phile from a subdirectory

Use this if you plan to host Phile from http://yourdomain.com/blog

An example Nginx config:
```
  location /blog {
    try_files $uri $uri/ @blog;
  }

  location @blog {
    rewrite ^/blog/(.*)$ /blog/index.php/$1;
  }
```
