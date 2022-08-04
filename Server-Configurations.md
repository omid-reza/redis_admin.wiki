# Server Configurations:

* ## UI mode:
When server is the running state, in the main page you can insert a new server information via the form.


* ## manually
  Go to ```servers.yaml``` in [config](https://github.com/omid-reza/redis_admin/tree/master/config) directory and put information in this file like this : 

```yaml
-
    name: localhost
    host: 127.0.0.1
    port: 6379
    password: null
    database: 0

```

Note:
1. the name is optional and you could set it Null if you do not want to give it a name.


  