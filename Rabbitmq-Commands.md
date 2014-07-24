**Enable Management Plugin**
```
rabbitmq-plugins enable rabbitmq_management
```
<br/>
**Stop Rabbitmq**
```
rabbitmqctl stop
```
<br/>
**Start Rabbitmq**
```
rabbitmq-server &
```
<br/>
**Create an 'admin' user with password 'admin' that has administrator permissions**
```
rabbitmqctl add_user admin admin
rabbitmqctl set_user_tags admin administrator
rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
```

<br/>
**Create an durable exchange 'ex01' of type 'topic'**
<br/>
_Note that this requires **rabbitmqadmin** command which does not come pre-installed. You will have to download it from the management console (http://your_rabbit_host:15672/cli/rabbitmqadmin) and put it on the path_
```
rabbitmqadmin declare exchange name=ex01 type=topic durable=true
```