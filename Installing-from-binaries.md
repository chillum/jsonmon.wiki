* Configure a MTA (Postfix, Exim) to deliver your mail, if you need mail notifications
* Download jsonmon for your system:
  * Linux: [x86-64](https://github.com/chillum/jsonmon/releases/download/v3.1.7/linux_amd64.zip) (recommended), [i386](https://github.com/chillum/jsonmon/releases/download/v3.1.7/linux_386.zip) or [ARM](https://github.com/chillum/jsonmon/releases/download/v3.1.7/linux_arm.zip) (v7 or later)
  * [macOS](https://github.com/chillum/jsonmon/releases/download/v3.1.7/mac.zip) (10.8 or greater)
  * [Windows](https://github.com/chillum/jsonmon/releases/download/v3.1.7/windows.zip) (beta) [64-bit]
* Create a [configuration file](https://github.com/chillum/jsonmon/wiki/Configuration) at `config.yml`
* Launch it:
  * Try `jsonmon config.yml` to assure, everything works
  * Set up the service: see examples for [Linux](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service), [macOS](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.plist) and [Windows](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.bat)