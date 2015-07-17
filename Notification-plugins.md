jsonmon 1.1 or greater supports custom notifications, that is: not only by mail.

In order to use that, you will need to write a plug-in.  
Essentialy, that's a script or a program that accepts three arguments:

1. `true` or `false` string: this is the "failed" check value
2. check's name
3. more detailed message (if any)

That is: if we have this check:
```yaml
- name:   localhost
  web:    http://127.0.0.1
  alert:  ./slack.sh
```

When it fails, we run:  
`./slack.sh true localhost "Get http://127.0.0.1: dial tcp 127.0.0.1:80: connection refused"`

When it comes back, we run:  
`./slack.sh false localhost`

See [slack.sh](https://github.com/chillum/jsonmon/blob/master/examples/slack.sh) for a real-world example