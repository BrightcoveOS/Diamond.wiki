MonitCollector
=====

Collect the monit stats and report on cpu/memory for monitored processes

#### Dependencies

 * monit serving up /_status

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.app_thin_8101.cpu.percent 0.9
servers.hostname.app_thin_8101.memory.kilobyte_usage 216104
servers.hostname.app_thin_8102.cpu.percent 1.1
servers.hostname.app_thin_8102.memory.kilobyte_usage 212736
servers.hostname.app_thin_8103.cpu.percent 0.9
servers.hostname.app_thin_8103.memory.kilobyte_usage 204948
servers.hostname.app_thin_8104.cpu.percent 0.9
servers.hostname.app_thin_8104.memory.kilobyte_usage 212464
servers.hostname.cron.cpu.percent 0.0
servers.hostname.cron.memory.kilobyte_usage 1036
servers.hostname.haproxy.cpu.percent 0.0
servers.hostname.haproxy.memory.kilobyte_usage 4040
servers.hostname.nginx.cpu.percent 0.0
servers.hostname.nginx.memory.kilobyte_usage 18684
servers.hostname.postfix.cpu.percent 0.0
servers.hostname.postfix.memory.kilobyte_usage 2304
servers.hostname.rsyslogd.cpu.percent 0.0
servers.hostname.rsyslogd.memory.kilobyte_usage 2664
servers.hostname.sshd.cpu.percent 0.0
servers.hostname.sshd.memory.kilobyte_usage 2588
```

