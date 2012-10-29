FilestatCollector
=====

Uses /proc/sys/fs/file-nr to collect data on number of open files

#### Dependencies

 * /proc/sys/fs/file-nr

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
</table>

#### Example Output

```
servers.hostname.files.assigned 576
servers.hostname.files.max 4835852
servers.hostname.files.unused 0
```

