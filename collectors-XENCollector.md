XENCollector
=====

The XENCollector grabs usage/allocation metrics using libvirt

#### Dependencies
 * python-libvirt

#### Options - [Generic Options](Configuration)

<table><tr><th>Setting</th><th>Default</th><th>Description</th><th>Type</th></tr>
<tr><td>byte_unit</td><td>byte</td><td>Default numeric output(s)</td><td>str</td></tr>
<tr><td>enabled</td><td>False</td><td>Enable collecting these metrics</td><td>bool</td></tr>
<tr><td>measure_collector_time</td><td>False</td><td>Collect the collector run time in ms</td><td>bool</td></tr>
</table>

#### Example Output

```
servers.hostname.xen.AllocatedCores 8.0
servers.hostname.xen.DiskFree 297968580.0
servers.hostname.xen.FreeCores 0.0
servers.hostname.xen.InstalledMem 48262.0
servers.hostname.xen.MemAllocated 24576.0
servers.hostname.xen.MemFree 23686.0
servers.hostname.xen.TotalCores 8.0
```

### This file was generated from the python source
### Please edit the source to make changes

