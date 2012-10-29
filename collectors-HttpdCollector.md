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
servers.hostname.httpd.BusyWorkers 9
servers.hostname.httpd.BytesPerReq 5418
servers.hostname.httpd.BytesPerSec 165
servers.hostname.httpd.IdleWorkers 0
servers.hostname.httpd.ReqPerSec 0
servers.hostname.httpd.TotalAccesses 8314
```

