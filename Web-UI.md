We provide a very simplistic example Web UI for [jsonmon](https://github.com/chillum/jsonmon/wiki).

It's an AngularJS app, so it's deployed as static HTML file.

It auto-reloads the server response once in 5 seconds. That is: no need to manually refresh the page.

From jsonmon v3.1 the Web UI is bundled with the program, i.e. works out of the box.  
Nevertheless, you may want to install the Web UI on nginx. Reasons:

* nginx supports SSL, HTTP basic auth and compressing the pages
* you may want to deploy a modified copy of the Web UI

### nginx configuration

1. `git clone https://github.com/chillum/jsonmon-ui /var/www/jsonmon`

2. Install [nginx](http://nginx.org) and configure a server as follows:
```nginx
server {
    listen 80;

    gzip            on;
    gzip_types      application/javascript application/json text/css;
    gzip_proxied    any;
    gzip_min_length 150;

    location / {
        root        /var/www/jsonmon/html;
        try_files   $uri $uri/index.html @api;
        add_header  X-Content-Type-Options "nosniff";
        add_header  X-Frame-Options "DENY";
    }
    location @api {
        proxy_pass  http://127.0.0.1:3000;
    }
}
```
You may want to use basic auth, SSL, virtual host name or some other tweaking.

You may also want to put your `favicon.ico` and `robots.txt` to the `html` directory.

If deploying jsonmon-ui and jsonmon to be used without Internet access, you will want to download [AngularJS 1](https://angularjs.org) and correct the path in `index.html`.