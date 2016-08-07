### `GET /status`
Prior to 2.0 this was `GET /`

#### Output example

```json
[
  {
    "name": "Yandex",
    "web": "https://ya.ru",
    "failed": false
  },
  {
    "web": "http://192.168.6.1",
    "failed": false,
    "since": "2015-07-10T22:12:49+03:00"
  },
  {
    "shell": "ping -t 1 192.168.6.1",
    "failed": true,
    "since": "2015-07-10T22:12:54+03:00"
  }
]
```

#### Specification

* `name`: Human-readable description (optional)
* `web`: Web check URL
* `shell`: Shell check command
* `failed`: true if the check failed :-)
* `since`: Last status change timestamp: that is the time, check
  flickered between failed and non-failed status.  
  If the check is up all the time since application (re)started, there is no `since` field

### GET /version

```json
{
  "jsonmon": "2.0.11",
  "runtime": "go1.6.2",
  "os": "darwin",
  "arch": "amd64"
}
```