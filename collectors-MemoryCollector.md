MemoryCollector
=====

This class collects data on memory utilization

/proc/meminfo is used to gather the data, which is returned in units of kB

#### Dependencies

* /proc/meminfo or psutil

#### Options

 * [Generic Options](Configuration)
 * detailed: Set to True to Collect all the nodes
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

