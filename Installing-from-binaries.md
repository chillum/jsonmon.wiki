* Configure a MTA (Postfix, Exim) to deliver your mail (if you need mail notifications)
* Download jsonmon for your system:
  * Linux: [x86-64](https://github.com/chillum/jsonmon/releases/download/v3.1/linux_amd64.zip) (recommended) or [i386](https://github.com/chillum/jsonmon/releases/download/v3.1/linux_386.zip)
  * [macOS](https://github.com/chillum/jsonmon/releases/download/v3.1/mac.zip) (10.7 or greater)
* Create a [configuration](https://github.com/chillum/jsonmon/wiki/Configuration) file at `/etc/jsonmon/config.yml`  
  Feel free to use any other file name and path
* Launch it:
  * Try `cd /etc/jsonmon && jsonmon config.yml` to assure, everything works  ;
    Unless you set up `HOST` and `PORT` env. variables it should be accessible at [http://localhost:3000](http://localhost:3000)
  * Set up the service: see the examples for [Linux](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service) and [macOS](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.plist)