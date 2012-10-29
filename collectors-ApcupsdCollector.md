ApcupsdCollector
=====

Collects the complete status of most American Power Conversion Corp. (APC) UPSes
provided you have the apcupsd daemon installed, properly configured and
running. It can access status information from any APC UPS attached to the
localhost or attached to any computer on the network which is running
apcuspd in NIS mode.

#### Dependencies

 * apcuspd in NIS mode

#### Options

 * [Generic Options](Configuration)
 * metrics: List of metrics. Valid metric keys can be found at (http://www.apcupsd.com/manual/manual.html#status-report-fields)
 * hostname: Hostname to collect from
 * enabled: Enable collecting these metrics
 * port: port to collect from. defaults to 3551
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.apcupsd.localhost.BATTV 27.3
servers.hostname.apcupsd.localhost.BCHARGE 100.0
servers.hostname.apcupsd.localhost.LINEV 124.0
servers.hostname.apcupsd.localhost.LOADPCT 5.0
servers.hostname.apcupsd.localhost.NUMXFERS 0.0
servers.hostname.apcupsd.localhost.TIMELEFT 73.9
servers.hostname.apcupsd.localhost.TONBATT 0.0
```

