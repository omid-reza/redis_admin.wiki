# Server Configurations:

* ## UI mode:
When server is running, in the main page you can insert a new server information.


* ## manually
  Go to ```servers.yaml``` in  [config](https://github.com/omid-reza/redis_admin/tree/master/config) directory and put information in this file like this : 

```yaml
-
    name: localhost
    host: 127.0.0.1
    port: 6379
    password: null
    database: 0

```

Note:
1. Name is optional and you can set it null if you are manipulating file manually.


  