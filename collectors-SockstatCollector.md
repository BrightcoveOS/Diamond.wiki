SockstatCollector
=====

Uses /proc/net/sockstat to collect data on number of open sockets

#### Dependencies

 * /proc/net/sockstat

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.sockets.tcp_alloc 13
servers.hostname.sockets.tcp_inuse 10
servers.hostname.sockets.tcp_mem 1
servers.hostname.sockets.tcp_orphan 0
servers.hostname.sockets.tcp_tw 1
servers.hostname.sockets.udp_inuse 0
servers.hostname.sockets.udp_mem 0
servers.hostname.sockets.used 118
```

