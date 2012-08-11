NagiosStatsCollector
=====

Shells out to get nagios statistics, which may or may not require sudo access

#### Dependencies

 * /usr/sbin/nagios3stats

#### Options

 * [Generic Options](Configuration)
 * bin: Path to nagios3stats binary
 * vars: What vars to collect
 * byte_unit: Default numeric output(s)
 * sudo_cmd: Path to sudo
 * use_sudo: Use sudo?
 * enabled: Enable collecting these metrics

#### Example Output

```
servers.hostname.AVGACTHSTEXT 4037
servers.hostname.AVGACTHSTLAT 196
servers.hostname.AVGACTSVCEXT 340
servers.hostname.AVGACTSVCLAT 242
servers.hostname.NUMACTHSTCHECKS5M 56
servers.hostname.NUMACTSVCCHECKS5M 1101
servers.hostname.NUMCACHEDHSTCHECKS5M 1
servers.hostname.NUMCACHEDSVCCHECKS5M 0
servers.hostname.NUMHSTACTCHK5M 56
servers.hostname.NUMHSTDOWN 0
servers.hostname.NUMHSTPSVCHK5M 0
servers.hostname.NUMHSTUNR 0
servers.hostname.NUMHSTUP 63
servers.hostname.NUMOACTHSTCHECKS5M 1
servers.hostname.NUMOACTSVCCHECKS5M 0
servers.hostname.NUMPARHSTCHECKS5M 55
servers.hostname.NUMPSVHSTCHECKS5M 0
servers.hostname.NUMPSVSVCCHECKS5M 0
servers.hostname.NUMSACTHSTCHECKS5M 55
servers.hostname.NUMSACTSVCCHECKS5M 1101
servers.hostname.NUMSERHSTCHECKS5M 0
servers.hostname.NUMSVCACTCHK5M 541
servers.hostname.NUMSVCCRIT 7
servers.hostname.NUMSVCOK 1409
servers.hostname.NUMSVCPSVCHK5M 0
servers.hostname.NUMSVCUNKN 0
servers.hostname.NUMSVCWARN 3
```

