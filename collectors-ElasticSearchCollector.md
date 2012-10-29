ElasticSearchCollector
=====

Collect the elasticsearch stats for the local node

#### Dependencies

 * urlib2

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>host</td><td>127.0.0.1</td><td></td><td>str</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
<tr><td>port</td><td>9200</td><td></td><td>int</td></tr>
</table>

#### Example Output

```
servers.hostname.elasticsearch.disk.reads.count 55996
servers.hostname.elasticsearch.disk.reads.size 1235387392
servers.hostname.elasticsearch.disk.writes.count 5808198
servers.hostname.elasticsearch.disk.writes.size 23287275520
servers.hostname.elasticsearch.http.current 1
servers.hostname.elasticsearch.indices.datastore.size 22724243633
servers.hostname.elasticsearch.indices.docs.count 11968062
servers.hostname.elasticsearch.indices.docs.deleted 2692068
servers.hostname.elasticsearch.process.cpu.percent 58
servers.hostname.elasticsearch.process.mem.resident 5192126464
servers.hostname.elasticsearch.process.mem.share 11075584
servers.hostname.elasticsearch.process.mem.virtual 7109668864
```

