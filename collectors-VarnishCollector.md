VarnishCollector
=====

VarnishCollector grabs stats from Varnish and submits them the Graphite

#### Dependencies

 * /usr/bin/varnishstat

#### Options

 *  [Generic Options](Configuration)

#### Example Output

All keys are prefixed with nodes.hostname by default

```
varnish.accept_fail
varnish.backend_busy
varnish.backend_conn
varnish.backend_fail
varnish.backend_recycle
varnish.backend_req
varnish.backend_retry
varnish.backend_reuse
varnish.backend_toolate
varnish.backend_unhealthy     
varnish.cache_hit
varnish.cache_hitpass
varnish.cache_miss
varnish.client_conn
varnish.client_drop
varnish.client_drop_late
varnish.client_req
varnish.dir_dns_cache_full
varnish.dir_dns_failed
varnish.dir_dns_hit
varnish.dir_dns_lookups
varnish.fetch_bad
varnish.fetch_chunked
varnish.fetch_close
varnish.fetch_eof
varnish.fetch_failed
varnish.fetch_head
varnish.fetch_length
varnish.fetch_oldhttp
varnish.fetch_zero
varnish.hcb_insert
varnish.hcb_lock
varnish.hcb_nolock
varnish.losthdr
varnish.n_backend
varnish.n_ban
varnish.n_ban_add
varnish.n_ban_dups
varnish.n_ban_obj_test
varnish.n_ban_re_test
varnish.n_ban_retire
varnish.n_expired
varnish.n_lru_moved
varnish.n_lru_nuked
varnish.n_object
varnish.n_objectcore
varnish.n_objecthead
varnish.n_objoverflow
varnish.n_objsendfile
varnish.n_objwrite
varnish.n_sess
varnish.n_sess_mem
varnish.n_vampireobject
varnish.n_vbc
varnish.n_vcl
varnish.n_vcl_avail
varnish.n_vcl_discard
varnish.n_waitinglist
varnish.n_wrk
varnish.n_wrk_create
varnish.n_wrk_drop
varnish.n_wrk_failed
varnish.n_wrk_lqueue
varnish.n_wrk_max
varnish.n_wrk_queued
varnish.s_bodybytes
varnish.s_fetch
varnish.s_hdrbytes
varnish.s_pass
varnish.s_pipe
varnish.s_req
varnish.s_sess
varnish.sess_closed
varnish.sess_herd
varnish.sess_linger
varnish.sess_pipeline
varnish.sess_readahead
varnish.shm_cont
varnish.shm_cycles
varnish.shm_flushes
varnish.shm_records
varnish.shm_writes
varnish.sms_balloc
varnish.sms_bfree
varnish.sms_nbytes
varnish.sms_nobj
varnish.sms_nreq
varnish.uptime
```
