MySQLCollector
=====


#### Dependencies

 * MySQLdb

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>db</td><td>yourdatabase</td><td>Database</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>host</td><td>localhost</td><td>Hostname</td><td>str</td></tr>
<tr><td>innodb</td><td>False</td><td>Collect SHOW ENGINE INNODB STATUS</td><td>str</td></tr>
<tr><td>master</td><td>False</td><td>Collect SHOW MASTER STATUS</td><td>str</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
<tr><td>passwd</td><td>yourpassword</td><td>Password</td><td>str</td></tr>
<tr><td>port</td><td>3306</td><td>Port</td><td>int</td></tr>
<tr><td>publish</td><td></td><td>Which rows of '[SHOW GLOBAL STATUS](http://dev.mysql.com/doc/refman/5.1/en/show-status.html)' you would like to publish. Leave unset to publish all</td><td></td></tr>
<tr><td>slave</td><td>False</td><td>Collect SHOW SLAVE STATUS</td><td>str</td></tr>
<tr><td>user</td><td>yourusername</td><td>Username</td><td>str</td></tr>
</table>

#### Example Output

```
__EXAMPLESHERE__
```

