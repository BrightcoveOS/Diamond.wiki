VMStatCollector
=====

Uses /proc/vmstat to collect data on virtual memory manager

#### Dependencies

 * /proc/vmstat

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.pgpgin 0.0
servers.hostname.pgpgout 9.2
servers.hostname.pswpin 0.0
servers.hostname.pswpout 0.0
```

