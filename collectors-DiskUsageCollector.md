DiskUsageCollector
=====

Collect IO Stats

 * http://www.kernel.org/doc/Documentation/iostats.txt

#### Dependencies

 * /proc/diskstats

#### Options

 * [Generic Options](Configuration)
 * sector_size: The size to use to calculate sector usage
 * enabled: Enable collecting these metrics
 * devices: A regex of which devices to gather metrics for. Defaults to md, sd, xvd, disk, and dm devices
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.sda.average_queue_length 0.0
servers.hostname.sda.average_request_size_kilobyte 10.6
servers.hostname.sda.await 0.0
servers.hostname.sda.concurrent_io 0.0
servers.hostname.sda.io 3.0
servers.hostname.sda.io_in_progress 0.0
servers.hostname.sda.io_milliseconds 0.0
servers.hostname.sda.io_milliseconds_weighted 0.0
servers.hostname.sda.iops 0.3
servers.hostname.sda.read_kilobyte_per_second 0.0
servers.hostname.sda.read_requests_merged_per_second 0.0
servers.hostname.sda.reads 0.0
servers.hostname.sda.reads_kilobyte 0.0
servers.hostname.sda.reads_merged 0.0
servers.hostname.sda.reads_milliseconds 0.0
servers.hostname.sda.reads_per_second 0.0
servers.hostname.sda.service_time 0.0
servers.hostname.sda.util_percentage 0.0
servers.hostname.sda.write_kilobyte_per_second 3.2
servers.hostname.sda.write_requests_merged_per_second 0.5
servers.hostname.sda.writes 3.0
servers.hostname.sda.writes_kilobyte 32.0
servers.hostname.sda.writes_merged 5.0
servers.hostname.sda.writes_milliseconds 0.0
servers.hostname.sda.writes_per_second 0.3
servers.hostname.sdb.average_queue_length 495700.0
servers.hostname.sdb.average_request_size_kilobyte 6.3
servers.hostname.sdb.await 0.8
servers.hostname.sdb.concurrent_io 0.5
servers.hostname.sdb.io 9214.0
servers.hostname.sdb.io_in_progress 0.0
servers.hostname.sdb.io_milliseconds 4957.0
servers.hostname.sdb.io_milliseconds_weighted 7492.0
servers.hostname.sdb.iops 921.4
servers.hostname.sdb.read_kilobyte_per_second 1862.4
servers.hostname.sdb.read_requests_merged_per_second 0.0
servers.hostname.sdb.reads 1164.0
servers.hostname.sdb.reads_kilobyte 18624.0
servers.hostname.sdb.reads_merged 0.0
servers.hostname.sdb.reads_milliseconds 7163.0
servers.hostname.sdb.reads_per_second 116.4
servers.hostname.sdb.service_time 0.5
servers.hostname.sdb.util_percentage 495.7
servers.hostname.sdb.write_kilobyte_per_second 3914.3
servers.hostname.sdb.write_requests_merged_per_second 201.7
servers.hostname.sdb.writes 8050.0
servers.hostname.sdb.writes_kilobyte 39143.0
servers.hostname.sdb.writes_merged 2017.0
servers.hostname.sdb.writes_milliseconds 337.0
servers.hostname.sdb.writes_per_second 805.0
```

