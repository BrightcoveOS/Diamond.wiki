LoadAverageCollector
=====

Uses /proc/loadavg to collect data on load average

#### Dependencies

 * /proc/loadavg

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.01 (0.0, 2)
servers.hostname.05 (0.32, 2)
servers.hostname.15 (0.56, 2)
servers.hostname.processes_running 1
servers.hostname.processes_total 235
```

