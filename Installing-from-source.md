* Supported platform: Unix (we require `/bin/sh` and `/usr/sbin/sendmail`)
* Configure a MTA (Postfix, Exim) to deliver your mail (if you need mail notifications)
* Install [Git](http://git-scm.com/download)
* Install [Go runtime](http://golang.org/doc/install) (1.5 or greater)
* Set [`GOPATH`](http://golang.org/doc/code.html#GOPATH)
* `go get -u github.com/chillum/jsonmon`
* Create a [configuration](https://github.com/chillum/jsonmon/wiki/Configuration) file at `/etc/jsonmon/config.yml`  
  Feel free to use any other file name and path
* Launch it:
  * Try `cd /etc/jsonmon && jsonmon config.yml` to assure, everything works;  
    Unless you set up `HOST` and `PORT` env. variables it should be accessible at [http://localhost:3000](http://localhost:3000)
  * Set up the service: see the examples for [Linux](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service) and [macOS](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.plist)