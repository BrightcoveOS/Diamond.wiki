NetscalerSNMPCollector
=====

SNMPCollector for Netscaler Metrics

NetScaler is a network appliance manufactured by Citrix providing level 4 load
balancing, firewall, proxy and VPN functions.

#### Options

 * [Generic Options](Configuration)
 * retries: Number of times to retry before bailing
 * byte_unit: Default numeric output(s)
 * exclude_service_type: list of service types to exclude (see MIB EntityProtocolType)
 * exclude_vserver_type: list of vserver types to exclude (see MIB EntityProtocolType)
 * enabled: Enable collecting these metrics
 * community: SNMP community
 * host: netscaler dns address
 * timeout: Seconds before timing out the snmp connection
 * port: Netscaler port to collect snmp data

#### Example Output

```
__EXAMPLESHERE__
```

