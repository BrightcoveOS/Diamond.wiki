CPUCollector
=====

The CPUCollector collects CPU utilization metric using /proc/stat.

#### Dependencies

 * /proc/stat

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.total.idle 2440.8
servers.hostname.total.iowait 0.2
servers.hostname.total.nice 0.0
servers.hostname.total.system 0.2
servers.hostname.total.user 0.4
```

