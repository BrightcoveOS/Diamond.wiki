RabbitMQCollector
=====

Collects data from RabbitMQ through the admin interface

#### Dependencies

 * pyrabbit

#### Options

 * [Generic Options](Configuration)
 * host: Hostname and port to collect from
 * password: Password
 * enabled: Enable collecting these metrics
 * user: Username
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.rabbitmq.key 4
servers.hostname.rabbitmq.more_keys.nested_key 3
servers.hostname.rabbitmq.queues.test_queue.key 2
servers.hostname.rabbitmq.queues.test_queue.more_keys.nested_key 1
```

