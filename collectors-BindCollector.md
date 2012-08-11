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

```
servers.hostname.nsstat.AuthQryRej 0.0
servers.hostname.nsstat.QryAuthAns 0.0
servers.hostname.nsstat.QryDropped 0.0
servers.hostname.nsstat.QryDuplicate 0.0
servers.hostname.nsstat.QryFORMERR 0.0
servers.hostname.nsstat.QryFailure 0.0
servers.hostname.nsstat.QryNXDOMAIN 0.0
servers.hostname.nsstat.QryNoauthAns 0.0
servers.hostname.nsstat.QryNxrrset 0.0
servers.hostname.nsstat.QryRecursion 0.0
servers.hostname.nsstat.QryReferral 0.0
servers.hostname.nsstat.QrySERVFAIL 0.0
servers.hostname.nsstat.QrySuccess 0.0
servers.hostname.nsstat.RecQryRej 0.0
servers.hostname.nsstat.ReqBadEDNSVer 0.0
servers.hostname.nsstat.ReqBadSIG 0.0
servers.hostname.nsstat.ReqEdns0 0.0
servers.hostname.nsstat.ReqSIG0 0.0
servers.hostname.nsstat.ReqTCP 0.0
servers.hostname.nsstat.ReqTSIG 0.0
servers.hostname.nsstat.Requestv4 0.0
servers.hostname.nsstat.Requestv6 0.0
servers.hostname.nsstat.RespEDNS0 0.0
servers.hostname.nsstat.RespSIG0 0.0
servers.hostname.nsstat.RespTSIG 0.0
servers.hostname.nsstat.Response 0.0
servers.hostname.nsstat.TruncatedResp 0.0
servers.hostname.nsstat.UpdateBadPrereq 0.0
servers.hostname.nsstat.UpdateDone 0.0
servers.hostname.nsstat.UpdateFail 0.0
servers.hostname.nsstat.UpdateFwdFail 0.0
servers.hostname.nsstat.UpdateRej 0.0
servers.hostname.nsstat.UpdateReqFwd 0.0
servers.hostname.nsstat.UpdateRespFwd 0.0
servers.hostname.nsstat.XfrRej 0.0
servers.hostname.nsstat.XfrReqDone 0.0
servers.hostname.queries.A 0.0
servers.hostname.requests.QUERY 0.0
servers.hostname.sockstat.FDWatchClose 0.0
servers.hostname.sockstat.FDwatchConn 0.0
servers.hostname.sockstat.FDwatchConnFail 0.0
servers.hostname.sockstat.FDwatchRecvErr 0.0
servers.hostname.sockstat.FDwatchSendErr 0.0
servers.hostname.sockstat.FdwatchBindFail 0.0
servers.hostname.sockstat.TCP4Accept 0.0
servers.hostname.sockstat.TCP4AcceptFail 0.0
servers.hostname.sockstat.TCP4BindFail 0.0
servers.hostname.sockstat.TCP4Close 0.0
servers.hostname.sockstat.TCP4Conn 0.0
servers.hostname.sockstat.TCP4ConnFail 0.0
servers.hostname.sockstat.TCP4Open 0.0
servers.hostname.sockstat.TCP4OpenFail 0.0
servers.hostname.sockstat.TCP4RecvErr 0.0
servers.hostname.sockstat.TCP4SendErr 0.0
servers.hostname.sockstat.TCP6Accept 0.0
servers.hostname.sockstat.TCP6AcceptFail 0.0
servers.hostname.sockstat.TCP6BindFail 0.0
servers.hostname.sockstat.TCP6Close 0.0
servers.hostname.sockstat.TCP6Conn 0.0
servers.hostname.sockstat.TCP6ConnFail 0.0
servers.hostname.sockstat.TCP6Open 0.0
servers.hostname.sockstat.TCP6OpenFail 0.0
servers.hostname.sockstat.TCP6RecvErr 0.0
servers.hostname.sockstat.TCP6SendErr 0.0
servers.hostname.sockstat.UDP4BindFail 0.0
servers.hostname.sockstat.UDP4Close 0.0
servers.hostname.sockstat.UDP4Conn 0.0
servers.hostname.sockstat.UDP4ConnFail 0.0
servers.hostname.sockstat.UDP4Open 0.0
servers.hostname.sockstat.UDP4OpenFail 0.0
servers.hostname.sockstat.UDP4RecvErr 0.0
servers.hostname.sockstat.UDP4SendErr 0.0
servers.hostname.sockstat.UDP6BindFail 0.0
servers.hostname.sockstat.UDP6Close 0.0
servers.hostname.sockstat.UDP6Conn 0.0
servers.hostname.sockstat.UDP6ConnFail 0.0
servers.hostname.sockstat.UDP6Open 0.0
servers.hostname.sockstat.UDP6OpenFail 0.0
servers.hostname.sockstat.UDP6RecvErr 0.0
servers.hostname.sockstat.UDP6SendErr 0.0
servers.hostname.sockstat.UnixAccept 0.0
servers.hostname.sockstat.UnixAcceptFail 0.0
servers.hostname.sockstat.UnixBindFail 0.0
servers.hostname.sockstat.UnixClose 0.0
servers.hostname.sockstat.UnixConn 0.0
servers.hostname.sockstat.UnixConnFail 0.0
servers.hostname.sockstat.UnixOpen 0.0
servers.hostname.sockstat.UnixOpenFail 0.0
servers.hostname.sockstat.UnixRecvErr 0.0
servers.hostname.sockstat.UnixSendErr 0.0
servers.hostname.view._default.resstat.EDNS0Fail 0.0
servers.hostname.view._default.resstat.FORMERR 0.0
servers.hostname.view._default.resstat.GlueFetchv4 0.0
servers.hostname.view._default.resstat.GlueFetchv4Fail 0.0
servers.hostname.view._default.resstat.GlueFetchv6 0.0
servers.hostname.view._default.resstat.GlueFetchv6Fail 0.0
servers.hostname.view._default.resstat.Lame 0.0
servers.hostname.view._default.resstat.Mismatch 0.0
servers.hostname.view._default.resstat.NXDOMAIN 0.0
servers.hostname.view._default.resstat.OtherError 0.0
servers.hostname.view._default.resstat.QryRTT10 0.0
servers.hostname.view._default.resstat.QryRTT100 0.0
servers.hostname.view._default.resstat.QryRTT1600 0.0
servers.hostname.view._default.resstat.QryRTT1600+ 0.0
servers.hostname.view._default.resstat.QryRTT500 0.0
servers.hostname.view._default.resstat.QryRTT800 0.0
servers.hostname.view._default.resstat.QueryAbort 0.0
servers.hostname.view._default.resstat.QuerySockFail 0.0
servers.hostname.view._default.resstat.QueryTimeout 0.0
servers.hostname.view._default.resstat.Queryv4 0.0
servers.hostname.view._default.resstat.Queryv6 0.0
servers.hostname.view._default.resstat.Responsev4 0.0
servers.hostname.view._default.resstat.Responsev6 0.0
servers.hostname.view._default.resstat.Retry 0.0
servers.hostname.view._default.resstat.SERVFAIL 0.0
servers.hostname.view._default.resstat.Truncated 0.0
servers.hostname.view._default.resstat.ValAttempt 0.0
servers.hostname.view._default.resstat.ValFail 0.0
servers.hostname.view._default.resstat.ValNegOk 0.0
servers.hostname.view._default.resstat.ValOk 0.0
servers.hostname.zonestat.AXFRReqv4 0.0
servers.hostname.zonestat.AXFRReqv6 0.0
servers.hostname.zonestat.IXFRReqv4 0.0
servers.hostname.zonestat.IXFRReqv6 0.0
servers.hostname.zonestat.NotifyInv4 0.0
servers.hostname.zonestat.NotifyInv6 0.0
servers.hostname.zonestat.NotifyOutv4 0.0
servers.hostname.zonestat.NotifyOutv6 0.0
servers.hostname.zonestat.NotifyRej 0.0
servers.hostname.zonestat.SOAOutv4 0.0
servers.hostname.zonestat.SOAOutv6 0.0
servers.hostname.zonestat.XfrFail 0.0
servers.hostname.zonestat.XfrSuccess 0.0
```

