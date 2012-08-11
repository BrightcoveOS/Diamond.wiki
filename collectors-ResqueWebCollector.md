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
servers.hostname.failed.total 38667
servers.hostname.pending.current 2
servers.hostname.processed.total 11686516
servers.hostname.queue.low.current 4
servers.hostname.queue.mail.current 3
servers.hostname.queue.normal.current 1
servers.hostname.queue.realtime.current 9
servers.hostname.workers.current 9
servers.hostname.working.current 2
```

