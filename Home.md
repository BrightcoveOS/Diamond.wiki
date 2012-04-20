Diamond is a python daemon that collects system metrics and publishes them to Graphite or other supported handlers.
It is capable of collecting cpu, memory, network, i/o, load and disk metrics.  Additionally,
it features an API for implementing custom collectors for gathering metrics from almost any source.

====

## [Installation and requirements](wiki/Installation)
## [Usage](wiki/Usage)
## [Configuration](wiki/Configuration)
## [Contributors](wiki/Contributors)
## [Coding Standards](wiki/CodingStandards)

====

## Handlers
- [ArchiveHandler](wiki/handler-ArchiveHandler)
- [GmetricHandler](wiki/handler-GmetricHandler)
- [GraphiteHandler](wiki/handler-GraphiteHandler)
- [GraphitePickleHandler](wiki/handler-GraphitePickleHandler)
- [NullHandler](wiki/handler-NullHandler)
- [MysqlHandler](wiki/handler-MysqlHandler)

====

## Collectors
- [ConnTrackCollector](wiki/collectors-ConnTrackCollector)
- [CPUCollector](wiki/collectors-CPUCollector)
- [DiskSpaceCollector](wiki/collectors-DiskSpaceCollector)
- [DiskUsageCollector](wiki/collectors-DiskUsageCollector)
- [ExampleCollector](wiki/collectors-ExampleCollector)
- [FilestatCollector](wiki/collectors-FilestatCollector)
- [HAProxyCollector](wiki/collectors-HAProxyCollector)
- [HttpdCollector](wiki/collectors-HttpdCollector)
- [InterruptCollector](wiki/collectors-InterruptCollector)
- [KSMCollector](wiki/collectors-KSMCollector)
- [LoadAverageCollector](wiki/collectors-LoadAverageCollector)
- [MemcachedCollector](wiki/collectors-MemcachedCollector)
- [MemoryCollector](wiki/collectors-MemoryCollector)
- [MongoDBCollector](wiki/collectors-MongoDBCollector)
- [MySQLCollector](wiki/collectors-MySQLCollector)
- [NetworkCollector](wiki/collectors-NetworkCollector)
- [NginxCollector](wiki/collectors-NginxCollector)
- [PingCollector](wiki/collectors-PingCollector)
- [RabbitMQCollector](wiki/collectors-RabbitMQCollector)
- [SNMPCollector](wiki/collectors-SNMPCollector)
- [SNMPInterfaceCollector](wiki/collectors-SNMPInterfaceCollector)
- [SensorsCollector](wiki/collectors-SensorsCollector)
- [SmartCollector](wiki/collectors-SmartCollector)
- [SockstatCollector](wiki/collectors-SockstatCollector)
- [TCPCollector](wiki/collectors-TCPCollector)
- [UPSCollector](wiki/collectors-UPSCollector)
- [UserScriptsCollector](wiki/collectors-UserScriptsCollector)
- [VMStatCollector](wiki/collectors-VMStatCollector)
- [VarnishCollector](wiki/collectors-VarnishCollector)
