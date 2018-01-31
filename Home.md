# Welcome to the zulip-cloud9 wiki!

### This page if mainly for all the documentation of errors
Note: that `zulip-dev start-services` of services if you don't know which services is causing problems.

#### rabbitmq-server service failure
While running `./tools/run-dev.py`
``` 
The provison will due to script `scripts/setup/configure-rabbitmq`.
or while running `./tools/run-dev.py`
2018-01-28 00:46:09.118 WARN [pika.adapters.base_connection] Connection to 127.0.0.1:5672 failed: [Errno 111] Connection refused
2018-01-28 00:46:09.118 WARN [pika.connection] Could not connect, 0 attempts left
2018-01-28 00:46:09.118 CRIT [zulip.queue] TornadoQueueClient couldn't connect to RabbitMQ, retrying in 2 secs...
```
Fix: `sudo service rabbitmq-server restart`

#### memcached service not running

```

#### postgresql service not running
```
psycopg2.OperationalError: could not connect to server: Connection refused
        Is the server running on host "0.0.0.0" and accepting
        TCP/IP connections on port 5432?
```
Fix: `sudo service postgresql start`

#### redis-server service is not running

`Error 111 connecting to 127.0.0.1:6379.` Connection refused. on website when
try to login. redis-server is not started, You need start the redis-server
Fix: `sudo service redis-server restart`










 