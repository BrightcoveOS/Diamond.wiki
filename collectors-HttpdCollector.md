HttpdCollector
=====

Collect stats from Apache HTTPD server using mod_status

#### Dependencies

 * mod_status
 * httplib
 * urlparse

#### Options

 * [Generic Options](Configuration)
 * url: Url to server-status in auto format
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.BusyWorkers 9
servers.hostname.BytesPerReq 5418
servers.hostname.BytesPerSec 165
servers.hostname.IdleWorkers 0
servers.hostname.ReqPerSec 0
servers.hostname.TotalAccesses 8314
```

