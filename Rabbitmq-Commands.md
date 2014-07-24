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