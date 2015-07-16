* configure a MTA (Postfix, Exim) to deliver your mail
* download jsonmon for your system:
  * Linux: [x86-64](https://github.com/chillum/jsonmon/releases/download/v1.0/linux_amd64.zip) (recommended) or [i386](https://github.com/chillum/jsonmon/releases/download/v1.0/linux_386.zip)
  * [Mac OS X](https://github.com/chillum/jsonmon/releases/download/v1.0/mac.zip) (10.7 or greater)
* create a [configuration](https://github.com/chillum/jsonmon/wiki/Configuration) file at `/etc/jsonmon/config.yml`  
  feel free to use any other file name and path, but docs and examples use this location
* launch it:
  * try `jsonmon /etc/jsonmon/config.yml` to assure, everything works
  * use the [systemd service](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service) (modify this file to suit your needs)