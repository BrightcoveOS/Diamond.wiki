ResqueWebCollector
=====

Collects data for Resque Web

#### Dependencies

 * urllib2

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.resqueweb.failed.total 38667
servers.hostname.resqueweb.pending.current 2
servers.hostname.resqueweb.processed.total 11686516
servers.hostname.resqueweb.queue.low.current 4
servers.hostname.resqueweb.queue.mail.current 3
servers.hostname.resqueweb.queue.normal.current 1
servers.hostname.resqueweb.queue.realtime.current 9
servers.hostname.resqueweb.workers.current 9
servers.hostname.resqueweb.working.current 2
```

