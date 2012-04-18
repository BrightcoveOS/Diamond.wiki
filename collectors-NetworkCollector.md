NetworkCollector
=====

#### Dependencies

 * /proc/net/dev

#### Options

 *  [Generic Options](Configuration)
 * interfaces - List of interface types to collect

#### Example Output

All keys are prefixed with nodes.hostname by default

```
eth1.rx_megabyte
eth0.tx_megabyte
eth0.rx_megabyte
eth1.tx_megabyte
```
