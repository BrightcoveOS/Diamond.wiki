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
servers.hostname.nagiosstats.AVGACTHSTEXT 4037
servers.hostname.nagiosstats.AVGACTHSTLAT 196
servers.hostname.nagiosstats.AVGACTSVCEXT 340
servers.hostname.nagiosstats.AVGACTSVCLAT 242
servers.hostname.nagiosstats.NUMACTHSTCHECKS5M 56
servers.hostname.nagiosstats.NUMACTSVCCHECKS5M 1101
servers.hostname.nagiosstats.NUMCACHEDHSTCHECKS5M 1
servers.hostname.nagiosstats.NUMCACHEDSVCCHECKS5M 0
servers.hostname.nagiosstats.NUMHSTACTCHK5M 56
servers.hostname.nagiosstats.NUMHSTDOWN 0
servers.hostname.nagiosstats.NUMHSTPSVCHK5M 0
servers.hostname.nagiosstats.NUMHSTUNR 0
servers.hostname.nagiosstats.NUMHSTUP 63
servers.hostname.nagiosstats.NUMOACTHSTCHECKS5M 1
servers.hostname.nagiosstats.NUMOACTSVCCHECKS5M 0
servers.hostname.nagiosstats.NUMPARHSTCHECKS5M 55
servers.hostname.nagiosstats.NUMPSVHSTCHECKS5M 0
servers.hostname.nagiosstats.NUMPSVSVCCHECKS5M 0
servers.hostname.nagiosstats.NUMSACTHSTCHECKS5M 55
servers.hostname.nagiosstats.NUMSACTSVCCHECKS5M 1101
servers.hostname.nagiosstats.NUMSERHSTCHECKS5M 0
servers.hostname.nagiosstats.NUMSVCACTCHK5M 541
servers.hostname.nagiosstats.NUMSVCCRIT 7
servers.hostname.nagiosstats.NUMSVCOK 1409
servers.hostname.nagiosstats.NUMSVCPSVCHK5M 0
servers.hostname.nagiosstats.NUMSVCUNKN 0
servers.hostname.nagiosstats.NUMSVCWARN 3
```

