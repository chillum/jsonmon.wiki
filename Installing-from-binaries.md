* configure a MTA (Postfix, Exim) to deliver your mail
* download jsonmon for your system:
  * Linux: [x86-64](https://github.com/chillum/jsonmon/releases/download/v3.1/linux_amd64.zip) (recommended) or [i386](https://github.com/chillum/jsonmon/releases/download/v3.1/linux_386.zip)
  * [macOS](https://github.com/chillum/jsonmon/releases/download/v3.1/mac.zip) (10.7 or greater)
* create a [configuration](https://github.com/chillum/jsonmon/wiki/Configuration) file at `/etc/jsonmon/config.yml`  
  feel free to use any other file name and path
* launch it:
  * try `cd /etc/jsonmon && jsonmon config.yml` to assure, everything works  
    (unless you set up `HOST` and `PORT` env. variables it should be accessible at [http://localhost:3000](http://localhost:3000))
  * set up the service: see the examples for [Linux](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service) and [OS X](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.plist)