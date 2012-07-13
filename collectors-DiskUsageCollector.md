DiskUsageCollector
=====

Collect IO Stats

 * http://www.kernel.org/doc/Documentation/iostats.txt
 
#### Dependencies

 * /proc/diskstats
 
#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * devices: A regex of which devices to gather metrics for. Defaults to md, sd, and xvd devices
 * byte_unit: Default numeric output(s)

#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

