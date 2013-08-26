RabbitMQCollector
=====

Collects data from RabbitMQ through the admin interface

#### Notes
 * if two vhosts have the queues with the same name, the metrics will collide

#### Dependencies

 * pyrabbit

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>host</td><td>localhost:55672</td><td>Hostname and port to collect from</td><td>str</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
<tr><td>password</td><td>guest</td><td>Password</td><td>str</td></tr>
<tr><td>queues</td><td></td><td>Queues to publish. Leave empty to publish all.</td><td></td></tr>
<tr><td>user</td><td>guest</td><td>Username</td><td>str</td></tr>
</table>

#### Example Output

```
servers.hostname.rabbitmq.key 4
servers.hostname.rabbitmq.more_keys.nested_key 3
servers.hostname.rabbitmq.queues.test_queue.key 2
servers.hostname.rabbitmq.queues.test_queue.more_keys.nested_key 1
```

### This file was generated from the python source
### Please edit the source to make changes

