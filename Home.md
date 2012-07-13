Diamond is a python daemon that collects system metrics and publishes them to Graphite or other supported handlers.
It is capable of collecting cpu, memory, network, i/o, load and disk metrics.  Additionally,
it features an API for implementing custom collectors for gathering metrics from almost any source.

====

## [Installation and requirements](wiki/Installation)
## [Usage](wiki/Usage)
## [Configuration](wiki/Configuration)
## [Contributors](wiki/Contributors)
## [Coding Standards](wiki/CodingStandards)

## [Collectors](wiki/Collectors)

====

## Handlers
- [ArchiveHandler](wiki/handler-ArchiveHandler)
- [GmetricHandler](wiki/handler-GmetricHandler)
- [GraphiteHandler](wiki/handler-GraphiteHandler)
- [GraphitePickleHandler](wiki/handler-GraphitePickleHandler)
- [NullHandler](wiki/handler-NullHandler)
- [MysqlHandler](wiki/handler-MysqlHandler)
