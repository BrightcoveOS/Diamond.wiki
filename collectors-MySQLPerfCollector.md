MySQLPerfCollector
=====


Diamond collector that monitors relevant MySQL performance_schema values
For now only monitors replication load

[Blog](http://bit.ly/PbSkbN) announcement.

[Sniplet](http://bit.ly/SHwYhT) to build example graph.

#### Dependencies

 * MySQLdb
 * MySQL 5.5.3+

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>db</td><td>performance_schema</td><td>Database</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>host</td><td>localhost</td><td>Hostname</td><td>str</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
<tr><td>passwd</td><td>yourpassword</td><td>Password</td><td>str</td></tr>
<tr><td>port</td><td>3306</td><td>Port</td><td>int</td></tr>
<tr><td>slave</td><td>False</td><td>Collect Slave Replication Metrics</td><td>str</td></tr>
<tr><td>user</td><td>yourusername</td><td>Username</td><td>str</td></tr>
</table>

#### Example Output

```
__EXAMPLESHERE__
```

