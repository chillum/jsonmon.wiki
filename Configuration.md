The `config.yml` should be located in current directory

#### Example

```yaml
- name:   Yandex
  web:    https://ya.ru

- web:    http://192.168.6.1
  repeat: 10
  notify: me@localhost

- shell:  ping -t 1 192.168.6.1
  repeat: 2
```

#### Specification

* `name`: human-readable description to show instead of the actual URL/command (optional)
* `web`: URL for a Web check
* `shell`: shell check command
* `repeat`: seconds between re-checking; defaults to `60`
* `notify`: email address to send notifications  
If nothing specified, will not alert check status by mail, but still writes it it log  
In order to use multiple addresses, use `/etc/aliases`

#### Notes

Web checks are hardcoded to use three attempts in a row. This is a sane default, we may make a configuration variable of this when it will be requested. Web check succeeds only if URL returns HTTP status code 200.

Shell checks use only one attempt. They're considered successful or failed based on the return code.