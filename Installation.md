* configure a MTA (Postfix, Exim) to deliver your mail
* install [Git](http://git-scm.com/download) and [Node.js](https://nodejs.org) 0.12 or greater
* `git clone https://github.com/chillum/jsonmon.git; cd jsonmon; npm install`
* create a [configuration](https://github.com/chillum/jsonmon/wiki/Configuration) file
* launch it:
  * try `node --harmony server.js` to assure, everything works
  * use the [systemd service](https://github.com/chillum/jsonmon/blob/master/examples/jsonmon.service) (modify this file to suit your needs)