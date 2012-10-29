VMStatCollector
=====

Uses /proc/vmstat to collect data on virtual memory manager

#### Dependencies

 * /proc/vmstat

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>enabled</td><td>True</td><td>Enable collecting these metrics</td><td>str</td></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
</table>

#### Example Output

```
servers.hostname.vmstat.pgpgin 0.0
servers.hostname.vmstat.pgpgout 9.2
servers.hostname.vmstat.pswpin 0.0
servers.hostname.vmstat.pswpout 0.0
```

