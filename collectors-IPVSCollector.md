IPVSCollector
=====

Shells out to get ipvs statistics, which may or may not require sudo access

#### Dependencies

 * /usr/sbin/ipvsadmin

#### Options

 * [Generic Options](Configuration)
 * bin: Path to ipvsadm binary
 * sudo_cmd: Path to sudo
 * use_sudo: Use sudo?
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

