[![Build Status](https://travis-ci.org/chillum/jsonmon.svg?branch=master)](https://travis-ci.org/chillum/jsonmon)
* supported platform: Unix (we require `/bin/sh` and `/usr/sbin/sendmail`)
* configure a MTA (Postfix, Exim) to deliver your mail
* install [Git](http://git-scm.com/download)
* install [Go runtime](http://golang.org/doc/install)  
* set [`GOPATH`](http://golang.org/doc/code.html#GOPATH)
* `go get github.com/chillum/jsonmon`
* create a [configuration](https://github.com/chillum/jsonmon/wiki/Configuration) file at `/etc/jsonmon/config.yml`  
  feel free to use any other file name and path, but docs and examples use this location
* launch it:
  * try `jsonmon /etc/jsonmon/config.yml` to assure, everything works
  * use the [systemd service](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service) (modify this file to suit your needs)