jsonmon was designed to be simple, lightweight and easy to configure as possible.

We don't have a UI to configure the system, you should write a config
file. Frankly, that's the way, that works best for automation.

We have a [JSON API](JSON API) (also suitable as poor man's Web UI). It's possible to make any custom
Web UI to view your status.
You may want to set up `HOST` and `PORT`
environment variables, they default to `localhost` and `3000`.

We support only two types of checks: shell and Web. You can make any
checks with this system by using [Ansible](http://docs.ansible.com),
shell scripts or other tool of your choice. If you need a complex Web check, you may want to use
[PhantomJS](http://phantomjs.org) or
[Selenium](http://www.seleniumhq.org) scenarios.

Web checks are hardcoded to use three attempts in a row. This
is a sane default, we may make a configuration variable of this when
it will be requested. Web check succeeds only if URL returns HTTP status code 200.

Shell checks use only one attempt. They're considered successful or failed
based on the return code.

We don't use repeated notifications. They're useless. We send one
notification when the problem arises and the second -- when it's OK
again.