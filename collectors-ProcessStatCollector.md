ProcessStatCollector
=====

The ProcessStatCollector collects metrics on process stats from
/proc/stat

#### Dependencies

 * /proc/stat

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.proc.btime 1319181102
servers.hostname.proc.ctxt 1791
servers.hostname.proc.processes 2
servers.hostname.proc.procs_blocked 0
servers.hostname.proc.procs_running 1
```

