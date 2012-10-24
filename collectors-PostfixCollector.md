PostfixCollector
=====

Collect stats from postfix-stats. postfix-stats is a simple threaded stats
aggregator for Postfix. When running as a syslog destination, it can be used to
get realtime cumulative stats.

#### Dependencies

 * json
 * socket
 * StringIO
 * [postfix-stats](https://github.com/disqus/postfix-stats)

#### Options

 * [Generic Options](Configuration)
 * host: Hostname to coonect to
 * enabled: Enable collecting these metrics
 * port: Port to connect to
 * byte_unit: Default numeric output(s)

#### Example Output

```
__EXAMPLESHERE__
```

