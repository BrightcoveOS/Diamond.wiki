DiskSpaceCollector
=====

Uses /proc/mounts and os.statvfs() to get disk space usage

#### Dependencies

 * /proc/mounts

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * exclude_filters: A list of regex patterns. Any filesystem matching any of these patterns will be excluded from disk space metrics collection
Examples:
       exclude_filters = ,                 # no exclude filters at all
       exclude_filters = ^/boot, ^/mnt     # exclude everything that begins /boot or /mnt
       exclude_filters = m,                # exclude everything that includes the letter 'm'

 * byte_unit: Default numeric output(s)
 * filesystems: filesystems to examine

#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

