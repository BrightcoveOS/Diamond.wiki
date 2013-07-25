PassengerCollector
=====

The PasengerCollector collects CPU utilization of apache,nginx and passenger process
It also captures memory utilized of passenger, apache and nginx processes
Four key attributes to be published - phusion_passenger_cpu, total_apache_memory, total_passenger_mem, total_nginx_mem

To utilize this function, make sure of the following
1. Make sure to have executable of passenger-memory-stats set in os PATH
2. run diamond as root user
3. Run with command: diamond start -c /etc/diamond/diamond.conf.

PS: Don't run diamond with /etc/init.d/diamond start as it resets the os PATH to some new value
sample os PATH= /usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/usr/local/sbin:/usr/sbin:/sbin:/usr/lib/ruby-1.9.2-p290/bin:/usr/lib/ruby-flo/bin
/usr/lib/ruby-flo/bin is a executable for passenger-memory-stats in this case

#### Dependencies

 * passenger-memory-stats

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
</table>

#### Example Output

```
__EXAMPLESHERE__
```

### This file was generated from the python source
### Please edit the source to make changes

