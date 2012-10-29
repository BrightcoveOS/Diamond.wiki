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
servers.hostname.xen.AllocatedCores 8.0
servers.hostname.xen.DiskFree 297968580.0
servers.hostname.xen.FreeCores 0.0
servers.hostname.xen.InstalledMem 48262.0
servers.hostname.xen.MemAllocated 24576.0
servers.hostname.xen.MemFree 23686.0
servers.hostname.xen.TotalCores 8.0
```

