HttpdCollector
=====

#### Dependencies

 * httplib
 * urlparse

#### Options

 * [Generic Options](Configuration)
 * url - Url to apache's server-status?auto

#### Example Output

All keys are prefixed with nodes.hostname by default

```
ReqPerSec
BytesPerSec
IdleWorkers
BytesPerReq
BusyWorkers
```
