BindCollector
=====

Collects stats from bind 9.5's statistics server

#### Dependencies

 * [bind 9.5](http://www.isc.org/software/bind/new-features/9.5) configured with libxml2 and statistics-channels

#### Options

 * [Generic Options](Configuration)
 * publish_view_meta: 
 * host: 
 * publish_view_bind: 
 * byte_unit: Default numeric output(s)
 * enabled: Enable collecting these metrics
 * port: 
 * publish: Available stats: 
 - resolver (Per-view resolver and cache statistics) 
 - server (Incoming requests and their answers) 
 - zonemgmt (Requests/responses related to zone management) 
 - sockets (Socket statistics) 
 - memory (Global memory usage) 


#### Example Output

All keys are prefixed with nodes.hostname by default

```
```

