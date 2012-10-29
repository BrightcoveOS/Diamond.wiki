HttpdCollector
=====

Collect stats from Apache HTTPD server using mod_status

#### Dependencies

 * mod_status
 * httplib
 * urlparse

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
<tr><td>url</td><td>http://localhost:8080/server-status?auto</td><td>Url to server-status in auto format</td><td>str</td></tr>
</table>

#### Example Output

```
servers.hostname.httpd.BusyWorkers 9
servers.hostname.httpd.BytesPerReq 5418
servers.hostname.httpd.BytesPerSec 165
servers.hostname.httpd.IdleWorkers 0
servers.hostname.httpd.ReqPerSec 0
servers.hostname.httpd.TotalAccesses 8314
```

