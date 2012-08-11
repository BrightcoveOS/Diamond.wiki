DiskSpaceCollector
=====

Uses /proc/mounts and os.statvfs() to get disk space usage

#### Dependencies

 * /proc/mounts

#### Examples

    exclude_filters = ,                 # no exclude filters at all
    exclude_filters = ^/boot, ^/mnt     # exclude everything that begins /boot or /mnt
    exclude_filters = m,                # exclude everything that includes the letter 'm'

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * exclude_filters: A list of regex patterns. Any filesystem matching any of these patterns will be excluded from disk space metrics collection
 * byte_unit: Default numeric output(s)
 * filesystems: filesystems to examine

#### Example Output

```
servers.hostname.root.gigabyte_avail (1020.962, 2)
servers.hostname.root.gigabyte_free (1090.826, 2)
servers.hostname.root.gigabyte_used (284.525, 2)
servers.hostname.root.inodes_avail 91229495
servers.hostname.root.inodes_free 91229495
servers.hostname.root.inodes_used 348873
```

