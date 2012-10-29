TCPCollector
=====

The TCPCollector class collects metrics on TCP stats

#### Dependencies

 * /proc/net/netstat

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>allowed_names</td><td>ListenOverflows, ListenDrops, TCPLoss, TCPTimeouts, TCPFastRetrans, TCPLostRetransmit, TCPForwardRetrans, TCPSlowStartRetrans</td><td>list of entries to collect</td><td>str</td></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
</table>

#### Example Output

```
servers.hostname.tcp.ListenDrops 0
servers.hostname.tcp.ListenOverflows 0
servers.hostname.tcp.TCPLoss 188
servers.hostname.tcp.TCPTimeouts 15265
```

