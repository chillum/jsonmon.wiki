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
  notify:
    - me@localhost
    - sales@server
```

#### Specification

* `name`: human-readable description to show instead of the actual URL/command (optional)
* `web`: URL for a Web check
* `shell`: shell check command
* `repeat`: seconds between re-checking; defaults to `60`
* `notify`: email address(es) to send notifications  
If nothing specified, will not alert check status by mail, but still writes it it log