DiskUsageCollector
=====

#### Dependencies
 
 * /proc/diskstats

#### Options

 * [Generic Options](Configuration)
 * devices: A regex of which devices to gather metrics for. Defaults to md, sd, and xvd devices

#### Example Output

All keys are prefixed with nodes.hostname by default

```
sda.write_kilobyte_per_second
sdb.io_in_progress
sda.iops
sda.io_milliseconds
sda.util_percentage
sda.writes_kilobyte
sdb.reads_per_second
sda.reads_per_second
sdb.average_queue_length
sdb.reads_milliseconds
sdb.reads_merged
sdb.reads_kilobyte
sda.reads_kilobyte
sda.io_in_progress
sdb.read_kilobyte_per_second
sda.reads_milliseconds
sdb.read_requests_merged_per_second
sdb.write_requests_merged_per_second
sda.read_kilobyte_per_second
sdb.concurrent_io
sda.service_time
sdb.write_kilobyte_per_second
sda.writes_per_second
sda.io_milliseconds_weighted
sda.writes_milliseconds
sda.await
sda.reads
sda.average_queue_length
sdb.io
sdb.io_milliseconds
sda.writes
sdb.average_request_size_kilobyte
sdb.iops
sda.read_requests_merged_per_second
sda.reads_merged
sda.average_request_size_kilobyte
sdb.io_milliseconds_weighted
sda.concurrent_io
sdb.await
sdb.writes_kilobyte
sdb.service_time
sdb.writes_per_second
sda.write_requests_merged_per_second
sdb.writes_milliseconds
sdb.writes_merged
sda.writes_merged
sdb.reads
sda.io
sdb.util_percentage
sdb.writes
```
