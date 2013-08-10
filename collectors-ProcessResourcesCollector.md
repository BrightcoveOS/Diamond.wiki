ProcessResourcesCollector
=====

A Diamond collector that collects memory usage of each process defined in it's
config file by matching them with their executable filepath or the process name.
This collector can also be used to collect memory usage for the Diamond process.

Example config file ProcessResourcesCollector.conf

```
enabled=True
unit=B
cpu_interval=0.1
[process]
[[postgres]]
exe=^\/usr\/lib\/postgresql\/+d.+d\/bin\/postgres$
name=^postgres,^pg

[[diamond]]
selfmon=True
```

exe and name are both lists of comma-separated regexps.

count_workers defined under [process] will determine whether to count how many
workers are there of processes which match this [process],
for example: cgi workers.

cpu_interval is the interval in seconds used to calculate cpu usage percentage.
From psutil's docs:

'''get_cpu_percent(interval=0.1)'''
Return a float representing the process CPU utilization as a percentage.
* When interval is > 0.0 compares process times to system CPU times elapsed
    before and after the interval (blocking).
* When interval is 0.0 compares process times to system CPU times
    elapsed since last call, returning immediately. In this case is recommended
    for accuracy that this function be called with at least 0.1 seconds between
    calls.
#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>cpu_interval</td><td>0.1</td><td>The time interval used to calculate cpu percentage<br>
* When interval is > 0.0 compares process times to system CPU times elapsed<br>
before and after the interval (blocking).<br>
* When interval is 0.0 compares process times to system CPU times<br>
elapsed since last call, returning immediately. In this case is recommended<br>
for accuracy that this function be called with at least 0.1 seconds between<br>
calls.</td><td>float</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
<tr><td>process</td><td></td><td>A subcategory of settings inside of which each collected process has it's configuration</td><td>str</td></tr>
<tr><td>unit</td><td>B</td><td>The unit in which memory data is collected.</td><td>str</td></tr>
</table>

#### Example Output

```
__EXAMPLESHERE__
```

### This file was generated from the python source
### Please edit the source to make changes

