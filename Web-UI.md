We have a very simplistic example Web UI for jsonmon.

It's an AngularJS app, so it's deployed as static HTML file.

It auto-reloads the server response once in 5 seconds. That is: no need to manually refresh the page.

### Installation
1. `git clone https://github.com/chillum/jsonmon-ui /etc/jsonmon/jsonmon-ui`

2. Install [nginx](http://nginx.org) and configure a server as follows:
```nginx
server {
    listen 80;

    gzip            on;
    gzip_types      application/javascript application/json text/css;
    gzip_proxied    any;
    gzip_min_length 150;

    location = /favicon.ico {
        log_not_found off;
    }
    location / {
        root        /etc/jsonmon/jsonmon-ui/html;
        try_files   $uri $uri/index.html @api;
        add_header  X-XSS-Protection "1; mode=block" always;
        add_header  X-Frame-Options "DENY" always;
        add_header  X-Content-Type-Options "nosniff" always;
    }
    location @api {
        add_header  X-XSS-Protection "1; mode=block" always;
        add_header  X-Frame-Options "DENY" always;
        proxy_pass  http://127.0.0.1:3000;
    }
}
```
You may want to use basic auth, SSL, virtual host name or some other tweaking.