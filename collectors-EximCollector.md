EximCollector
=====

Shells out to get the exim queue length

#### Dependencies

 * /usr/sbin/exim

#### Options

 * [Generic Options](Configuration)
 * bin: The path to the exim binary
 * sudo_cmd: Path to sudo
 * use_sudo: Use sudo?
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.exim.queuesize 33.0
```

