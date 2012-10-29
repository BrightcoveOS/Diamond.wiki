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
servers.hostname.corrupt-packets 1.0
servers.hostname.deferred-cache-inserts 2.0
servers.hostname.deferred-cache-lookup 3.0
servers.hostname.latency 4.0
servers.hostname.packetcache-hit 5.0
servers.hostname.packetcache-miss 6.0
servers.hostname.packetcache-size 7.0
servers.hostname.qsize-q 8.0
servers.hostname.query-cache-hit 9.0
servers.hostname.query-cache-miss 10.0
servers.hostname.recursing-answers 11.0
servers.hostname.recursing-questions 12.0
servers.hostname.servfail-packets 13.0
servers.hostname.tcp-answers 14.0
servers.hostname.tcp-queries 15.0
servers.hostname.timedout-packets 16.0
servers.hostname.udp-answers 17.0
servers.hostname.udp-queries 18.0
servers.hostname.udp4-answers 19.0
servers.hostname.udp4-queries 20.0
servers.hostname.udp6-answers 21.0
servers.hostname.udp6-queries 22.0
```

