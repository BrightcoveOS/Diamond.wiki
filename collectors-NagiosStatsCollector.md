NagiosStatsCollector
=====

Shells out to get nagios statistics, which may or may not require sudo access

#### Dependencies

 * /usr/sbin/nagios3stats

#### Options

 * [Generic Options](Configuration)
 * nagiosstats_cmd: Path to nagios3stats binary
 * vars: What vars to collect
 * byte_unit: Default numeric output(s)
 * sudo_cmd: Path to sudo
 * use_sudo: Use sudo?
 * enabled: Enable collecting these metrics

#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

