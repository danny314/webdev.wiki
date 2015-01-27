**Enable Management Plugin**
```bash
rabbitmq-plugins enable rabbitmq_management
```
<br/>
**Start Rabbitmq**
```bash
rabbitmq-server &
```

<br/>
**Stop Rabbitmq**
```bash
rabbitmqctl stop
```
<br/>
**Create an 'admin' user with password 'admin' that has administrator permissions**
```bash
rabbitmqctl add_user admin admin
rabbitmqctl set_user_tags admin administrator
rabbitmqctl set_permissions -p / admin ".*" ".*" ".*"
```

<br/>
**Create a durable exchange 'ex01' of type 'topic'**
<br/>
_Note that this requires **rabbitmqadmin** command which does not come pre-installed. You will have to download it from the management console (http://your_rabbit_host:15672/cli/rabbitmqadmin) and put it on the path_
```bash
rabbitmqadmin declare exchange name=ex01 type=topic durable=true
```

<br/>
**Create a durable queue 'q01'**
<br/>
```bash
rabbitmqadmin declare queue name=q01 durable=true
```

<br/>
**Bind the just created queue and exchange using a routing key**
<br/>
```bash
rabbitmqadmin declare binding source="ex01" destination_type="queue" destination="q01" routing_key="some_string"
```

<br/>
**List all queues (in detail) on this instance**
<br/>
```bash
rabbitmqadmin -f long -d 3 list queues
```

<br/>
**List all users on this instance**
<br/>
```bash
rabbitmqctl list_users
```
