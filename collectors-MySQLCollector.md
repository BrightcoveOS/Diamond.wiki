MySQLCollector
=====


#### Dependencies

 * MySQLdb

#### Options

 * [Generic Options](Configuration)
 * slave: Collect SHOW SLAVE STATUS
 * byte_unit: Default numeric output(s)
 * passwd: Password
 * db: Database
 * enabled: Enable collecting these metrics
 * publish: Which rows of '[SHOW GLOBAL STATUS](http://dev.mysql.com/doc/refman/5.1/en/show-status.html)' you would like to publish. Leave unset to publish all
 * host: Hostname
 * innodb: Collect SHOW ENGINE INNODB STATUS
 * user: Username
 * master: Collect SHOW MASTER STATUS
 * port: Port

#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

