NetscalerSNMPCollector
=====

SNMPCollector for Netscaler Metrics

NetScaler is a network appliance manufactured by Citrix providing level 4 load
balancing, firewall, proxy and VPN functions.

#### Options

 * [Generic Options](Configuration)
 * retries: Number of times to retry before bailing
 * host: netscaler dns address
 * byte_unit: Default numeric output(s)
 * timeout: Number of seconds before timing out the snmp connection
 * enabled: Enable collecting these metrics
 * port: Netscaler port to collect snmp data
 * community: SNMP community

#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

