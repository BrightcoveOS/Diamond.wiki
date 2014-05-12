ConnTrackCollector
=====

Shells out to get the value of sysctl net.netfilter.nf_conntrack_count and
net.netfilter.nf_conntrack_count_max

#### Dependencies

 * nf_conntrack module


#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>dir</td><td>/proc/sys/net/ipv4/netfilter</td><td>Directory with files of interest</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>files</td><td>ip_conntrack_count,ip_conntrack_max</td><td>List of files to collect statistics from</td><td>str</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
</table>

#### Example Output

```
servers.hostname.conntrack.ip_conntrack_count 33.0
servers.hostname.conntrack.ip_conntrack_max 36.0
```

### This file was generated from the python source
### Please edit the source to make changes

