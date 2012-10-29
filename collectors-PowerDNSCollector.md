PowerDNSCollector
=====

Collects all metrics exported by the powerdns nameserver using the
pdns_control binary.

#### Dependencies

 * pdns_control

#### Options

 * [Generic Options](Configuration)
 * bin: The path to the pdns_control binary
 * sudo_cmd: Path to sudo
 * use_sudo: Use sudo?
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.powerdns.corrupt-packets 1.0
servers.hostname.powerdns.deferred-cache-inserts 2.0
servers.hostname.powerdns.deferred-cache-lookup 3.0
servers.hostname.powerdns.latency 4.0
servers.hostname.powerdns.packetcache-hit 5.0
servers.hostname.powerdns.packetcache-miss 6.0
servers.hostname.powerdns.packetcache-size 7.0
servers.hostname.powerdns.qsize-q 8.0
servers.hostname.powerdns.query-cache-hit 9.0
servers.hostname.powerdns.query-cache-miss 10.0
servers.hostname.powerdns.recursing-answers 11.0
servers.hostname.powerdns.recursing-questions 12.0
servers.hostname.powerdns.servfail-packets 13.0
servers.hostname.powerdns.tcp-answers 14.0
servers.hostname.powerdns.tcp-queries 15.0
servers.hostname.powerdns.timedout-packets 16.0
servers.hostname.powerdns.udp-answers 17.0
servers.hostname.powerdns.udp-queries 18.0
servers.hostname.powerdns.udp4-answers 19.0
servers.hostname.powerdns.udp4-queries 20.0
servers.hostname.powerdns.udp6-answers 21.0
servers.hostname.powerdns.udp6-queries 22.0
```

