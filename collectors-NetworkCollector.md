NetworkCollector
=====

The NetworkCollector class collects metrics on network interface usage
using /proc/net/dev.

#### Dependencies

 * /proc/net/dev

#### Options

 * [Generic Options](Configuration)
 * interfaces: List of interface types to collect
 * enabled: Enable collecting these metrics
 * greedy: Greedy match interfaces
 * byte_unit: Default numeric output(s)

#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

