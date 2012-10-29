FilestatCollector
=====

Uses /proc/sys/fs/file-nr to collect data on number of open files

#### Dependencies

 * /proc/sys/fs/file-nr

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.files.assigned 576
servers.hostname.files.max 4835852
servers.hostname.files.unused 0
```

