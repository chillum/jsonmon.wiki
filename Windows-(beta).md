Upon a request of our user, we may support Windows some day.

Currently jsonmon on Windows is both usable and not complete.

Working parts include:

* you're able to run jsonmon from Windows
* jsonmon can write to Event Log
* if you have `sh.exe` in your PATH, shell checks will work

Not working: built-in SMTP notifications. See [issue #13](https://github.com/chillum/jsonmon/issues/13) for details.