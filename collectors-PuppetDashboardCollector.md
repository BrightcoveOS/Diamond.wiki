PuppetDashboardCollector
=====

Collect metrics from Puppet Dashboard

#### Dependencies

 * urllib2

#### Options

 * [Generic Options](Configuration)
 * path: Path to the dashboard
 * host: Hostname to collect from
 * enabled: Enable collecting these metrics
 * port: Port number to collect from
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.changed 10
servers.hostname.pending 0
servers.hostname.unchanged 4
servers.hostname.unreported 0
servers.hostname.unresponsive 3
```

