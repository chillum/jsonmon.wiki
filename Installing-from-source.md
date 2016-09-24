* supported platform: Unix (we require `/bin/sh` and `/usr/sbin/sendmail`)
* configure a MTA (Postfix, Exim) to deliver your mail
* install [Git](http://git-scm.com/download)
* install [Go runtime](http://golang.org/doc/install) (1.5 or greater)
* set [`GOPATH`](http://golang.org/doc/code.html#GOPATH)
* `go get -u github.com/chillum/jsonmon`
* create a [configuration](https://github.com/chillum/jsonmon/wiki/Configuration) file at `/etc/jsonmon/config.yml`  
  feel free to use any other file name and path
* launch it:
  * try `cd /etc/jsonmon && jsonmon config.yml` to assure, everything works
  * set up the service: see the examples for [Linux](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service) and [macOS](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.plist)