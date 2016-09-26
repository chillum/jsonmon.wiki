* Configure a MTA (Postfix, Exim) to deliver your mail (only if you need mail notifications)
* Download jsonmon for your system:
  * Linux: [x86-64](https://github.com/chillum/jsonmon/releases/download/v3.1/linux_amd64.zip) (recommended) or [i386](https://github.com/chillum/jsonmon/releases/download/v3.1/linux_386.zip)
  * [macOS](https://github.com/chillum/jsonmon/releases/download/v3.1/mac.zip) (10.7 or greater)
* Create a [configuration file](https://github.com/chillum/jsonmon/wiki/Configuration) at `/etc/jsonmon/config.yml`  
  (feel free to use any other file name and path)
* Launch it:
  * Try `jsonmon /etc/jsonmon/config.yml` to assure, everything works;  
    Unless you set `HOST` and `PORT` env. variables it should be accessible at [http://localhost:3000](http://localhost:3000)
  * Set up the service: see examples for [Linux](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service) and [macOS](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.plist)