KVMCollector
=====

Collects /sys/kernel/debug/kvm/*

#### Dependencies

 * /sys/kernel/debug/kvm

#### Options

 * [Generic Options](Configuration)
 * enabled: Enable collecting these metrics
 * byte_unit: Default numeric output(s)

#### Example Output

```
servers.hostname.efer_reload 0.0
servers.hostname.exits 1436135848.0
servers.hostname.fpu_reload 121764903.5
servers.hostname.halt_exits 544586282.6
servers.hostname.halt_wakeup 235093451.4
servers.hostname.host_state_reload 801854250.6
servers.hostname.hypercalls 0.0
servers.hostname.insn_emulation 1314391264.7
servers.hostname.insn_emulation_fail 0.0
servers.hostname.invlpg 0.0
servers.hostname.io_exits 248822813.2
servers.hostname.irq_exits 701647108.4
servers.hostname.irq_injections 986654069.6
servers.hostname.irq_window 162240965.2
servers.hostname.largepages 351789.4
servers.hostname.mmio_exits 20169.4
servers.hostname.mmu_cache_miss 1643.3
servers.hostname.mmu_flooded 0.0
servers.hostname.mmu_pde_zapped 0.0
servers.hostname.mmu_pte_updated 0.0
servers.hostname.mmu_pte_write 11144.0
servers.hostname.mmu_recycled 0.0
servers.hostname.mmu_shadow_zapped 384.7
servers.hostname.mmu_unsync 0.0
servers.hostname.nmi_injections 0.0
servers.hostname.nmi_window 0.0
servers.hostname.pf_fixed 355636.1
servers.hostname.pf_guest 0.0
servers.hostname.remote_tlb_flush 111.2
servers.hostname.request_irq 0.0
servers.hostname.signal_exits 0.0
servers.hostname.tlb_flush 0.0
```

