UserScriptsCollector
=====

Runs third party scripts and collects their output.

Scripts need to be +x and should output metrics in the form of

```
metric.path.a 1
metric.path.b 2
metric.path.c 3
```

They are not passed any arguments and if they return an error code, no metrics are collected.

#### Dependencies

 * [commands](http://docs.python.org/library/commands.html)

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * scripts_path: Path to find the scripts to run
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.example.1 42
servers.hostname.example.2 24
```

