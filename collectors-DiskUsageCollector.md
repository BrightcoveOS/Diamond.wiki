DiskUsageCollector
=====

Collect IO Stats

 * http://www.kernel.org/doc/Documentation/iostats.txt
 
#### Dependencies

 * /proc/diskstats
 
#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * devices: A regex of which devices to gather metrics for. Defaults to md, sd, and xvd devices
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.sda.average_queue_length 0.0
servers.hostname.sda.average_request_size_kilobyte 10.7
servers.hostname.sda.await 0.0
servers.hostname.sda.concurrent_io 0.0
servers.hostname.sda.io 0.3
servers.hostname.sda.io_in_progress 0.0
servers.hostname.sda.io_milliseconds 0.0
servers.hostname.sda.io_milliseconds_weighted 0.0
servers.hostname.sda.iops 0.03
servers.hostname.sda.read_kilobyte_per_second 0.0
servers.hostname.sda.read_requests_merged_per_second 0.0
servers.hostname.sda.reads 0.0
servers.hostname.sda.reads_kilobyte 0.0
servers.hostname.sda.reads_merged 0.0
servers.hostname.sda.reads_milliseconds 0.0
servers.hostname.sda.reads_per_second 0.0
servers.hostname.sda.service_time 0.0
servers.hostname.sda.util_percentage 0.0
servers.hostname.sda.write_kilobyte_per_second 0.32
servers.hostname.sda.write_requests_merged_per_second 0.05
servers.hostname.sda.writes 0.3
servers.hostname.sda.writes_kilobyte 3.2
servers.hostname.sda.writes_merged 0.5
servers.hostname.sda.writes_milliseconds 0.0
servers.hostname.sda.writes_per_second 0.03
servers.hostname.sdb.average_queue_length 49570.0
servers.hostname.sdb.average_request_size_kilobyte 6.3
servers.hostname.sdb.await 0.8
servers.hostname.sdb.concurrent_io 0.05
servers.hostname.sdb.io 921.4
servers.hostname.sdb.io_in_progress 0
servers.hostname.sdb.io_milliseconds 495.7
servers.hostname.sdb.io_milliseconds_weighted 749.2
servers.hostname.sdb.iops 92.14
servers.hostname.sdb.read_kilobyte_per_second 186.24
servers.hostname.sdb.read_requests_merged_per_second 0.0
servers.hostname.sdb.reads 116.4
servers.hostname.sdb.reads_kilobyte 1862.4
servers.hostname.sdb.reads_merged 0.0
servers.hostname.sdb.reads_milliseconds 716.3
servers.hostname.sdb.reads_per_second 11.64
servers.hostname.sdb.service_time 0.5
servers.hostname.sdb.util_percentage 49.57
servers.hostname.sdb.write_kilobyte_per_second 391.43
servers.hostname.sdb.write_requests_merged_per_second 20.17
servers.hostname.sdb.writes 805.0
servers.hostname.sdb.writes_kilobyte 3914.3
servers.hostname.sdb.writes_merged 201.7
servers.hostname.sdb.writes_milliseconds 33.7
servers.hostname.sdb.writes_per_second 80.5
```

