* Supported platform: Unix (we use `/bin/sh` and `/usr/sbin/sendmail`)
* Configure a MTA (Postfix, Exim) to deliver your mail, if you need mail notifications
* Install [Git](http://git-scm.com/download)
* Install [Go runtime](http://golang.org/doc/install) (1.26 and up are supported)
* `go install github.com/chillum/jsonmon@latest`
* Create a [configuration file](https://github.com/chillum/jsonmon/wiki/Configuration) at `config.yml`
* Launch it:
  * Try `jsonmon config.yml` to assure, everything works
  * Set up the service: see examples for [Linux](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service), [macOS](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.plist) and [Windows](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.bat)