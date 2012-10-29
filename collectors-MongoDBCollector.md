MongoDBCollector
=====

Collects all number values from the db.serverStatus() command, other
values are ignored.

#### Dependencies

 * pymongo

#### Options

 * [Generic Options](Configuration)
 * host: Hostname
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.mongo.db_keys.db_nested_key 1
servers.hostname.mongo.dbkey 2
```

