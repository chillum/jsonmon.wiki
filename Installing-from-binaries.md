* Configure a MTA (Postfix, Exim) to deliver your mail, if you need mail notifications
* Download jsonmon for your system:
  * Linux: [x86-64](https://github.com/chillum/jsonmon/releases/download/v3.1.16/linux_amd64.zip), [i386](https://github.com/chillum/jsonmon/releases/download/v3.1.16/linux_386.zip), or [arm](https://github.com/chillum/jsonmon/releases/download/v3.1.16/linux_arm.zip) (v7 or greater)
  * macOS (10.15 or greater): [Intel](https://github.com/chillum/jsonmon/releases/download/v3.1.16/mac_amd64.zip) or [Apple Silicon](https://github.com/chillum/jsonmon/releases/download/v3.1.16/mac_arm64.zip)
  * [Windows](https://github.com/chillum/jsonmon/releases/download/v3.1.16/windows.zip) ([beta](https://github.com/chillum/jsonmon/wiki/Windows-(beta)))
* Create a [configuration file](https://github.com/chillum/jsonmon/wiki/Configuration) at `config.yml`
* Launch it:
  * Try `jsonmon config.yml` to assure, everything works
  * Set up the service: see examples for [Linux](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service), [macOS](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.plist) and [Windows](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.bat)