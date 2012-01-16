Diamond is a python daemon that collects system metrics and publishes them to Graphite or other supported handlers.
It is capable of collecting cpu, memory, network, i/o, load and disk metrics.  Additionally,
it features an API for implementing custom collectors for gathering metrics from almost any source.

## [Installation and requirements](wiki/Installation)
## [Usage](Usage)
## [Configuration](Configuration)
## [Contributors](Contributors)

# Handlers
## [ArchiveHandler](handler-ArchiveHandler)
## [GmetricHandler](handler-GmetricHandler)
## [GraphiteHandler](handler-GraphiteHandler)
## [GraphitePickleHandler](handler-GraphitePickleHandler)
## [NullHandler](handler-NullHandler)

# Collectors
## [CPUCollector](collectors-CPUCollector)
## [DiskSpaceCollector](collectors-DiskSpaceCollector)
## [DiskUsageCollector](collectors-DiskUsageCollector)
## [ExampleCollector](collectors-ExampleCollector)
## [FilestatCollector](collectors-FilestatCollector)
## [HAProxyCollector](collectors-HAProxyCollector)
## [HttpdCollector](collectors-HttpdCollector)
## [InterruptCollector](collectors-InterruptCollector)
## [LoadAverageCollector](collectors-LoadAverageCollector)
## [MemoryCollector](collectors-MemoryCollector)
## [MongoDBCollector](collectors-MongoDBCollector)
## [MySQLCollector](collectors-MySQLCollector)
## [NetworkCollector](collectors-NetworkCollector)
## [NginxCollector](collectors-NginxCollector)
## [PingCollector](collectors-PingCollector)
## [SNMPCollector](collectors-SNMPCollector)
## [SNMPInterfaceCollector](collectors-SNMPInterfaceCollector)
## [SmartCollector](collectors-SmartCollector)
## [SockstatCollector](collectors-SockstatCollector)
## [TCPCollector](collectors-TCPCollector)
## [UserScriptsCollector](collectors-UserScriptsCollector)
## [VMStatCollector](collectors-VMStatCollector)
