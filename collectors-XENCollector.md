XENCollector
=====

The XENCollector grabs usage/allocation metrics using libvirt

#### Dependencies
 * python-libvirt

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.AllocatedCores 8.0
servers.hostname.DiskFree 297968580.0
servers.hostname.FreeCores 0.0
servers.hostname.InstalledMem 48262.0
servers.hostname.MemAllocated 24576.0
servers.hostname.MemFree 23686.0
servers.hostname.TotalCores 8.0
```

