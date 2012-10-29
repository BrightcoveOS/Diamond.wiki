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

```
servers.hostname.network.eth0.rx_megabyte (2.504, 2)
servers.hostname.network.eth0.tx_megabyte (4.707, 2)
servers.hostname.network.eth1.rx_megabyte (0.0, 2)
servers.hostname.network.eth1.tx_megabyte (0.0, 2)
```

