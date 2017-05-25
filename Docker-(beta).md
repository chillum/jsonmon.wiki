jsonmon's official Docker image contains Alpine Linux with busybox, curl and jsonmon

### Usage
* Create a [configuration file](https://github.com/chillum/jsonmon/wiki/Configuration) at `/srv/jsonmon/config.yml`.  
  You may want to put additional scripts to `/srv/jsonmon` as well.
* `docker run -p 3000:3000 --rm -v /srv/jsonmon:/etc/jsonmon chillum/jsonmon`

### Sendmail notes
`/usr/sbin/sendmail` from busybox assumes a SMTP relay is on `127.0.0.1:25`.  
Be sure to provide it if you need built-in e-mail notifications.