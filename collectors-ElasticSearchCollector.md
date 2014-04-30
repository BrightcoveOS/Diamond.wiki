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
<tr><td>logstash_mode</td><td>False</td><td>If 'indices' stats are gathered, remove the YYYY.MM.DD suffix from the index name (e.g. logstash-adm-syslog-2014.01.03) and use that as a bucket for all 'day' index stats.</td><td>bool</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
<tr><td>port</td><td>9200</td><td></td><td>int</td></tr>
<tr><td>stats</td><td>jvm, thread_pool, indices,</td><td>Available stats: <br>
 - jvm (JVM information) <br>
 - thread_pool (Thread pool information) <br>
 - indices (Individual index stats)<br>
</td><td>list</td></tr>
</table>

#### Example Output

```
servers.hostname.elasticsearch.cache.filter.evictions 9
servers.hostname.elasticsearch.cache.filter.size 1700
servers.hostname.elasticsearch.cache.id.size 98
servers.hostname.elasticsearch.fielddata.evictions 12
servers.hostname.elasticsearch.fielddata.size 1448
```

### This file was generated from the python source
### Please edit the source to make changes

