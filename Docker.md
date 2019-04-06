[jsonmon's official Docker image](https://hub.docker.com/r/chillum/jsonmon) contains Alpine Linux with busybox, curl and jsonmon

### Usage
* Create a [configuration file](https://github.com/chillum/jsonmon/wiki/Configuration) at `/srv/jsonmon/config.yml`.  
  You may want to put additional scripts to `/srv/jsonmon` as well.
* `docker run -p 3000:3000 --rm -v /srv/jsonmon:/etc/jsonmon chillum/jsonmon`

### Mail notifications
`/usr/sbin/sendmail` from busybox assumes a SMTP relay is on `127.0.0.1:25`.  
Be sure to provide it if you need built-in e-mail notifications.

### Customization

You may want to include additional software to your custom Docker image. Like this:

```dockerfile
FROM chillum/jsonmon
USER root
RUN ["apk", "--no-cache", "add", "nodejs"]
USER nobody
```