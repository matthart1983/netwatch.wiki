# Process attribution and eBPF

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/eBPF-Process-Attribution.md). Development-only behavior is labeled unreleased.

Linux can verify procfs socket ownership; eBPF SDK connect events provide corroborative hints rather than independently verified full-tuple ownership. A compiled feature, installed capability or loaded probe alone does not establish attribution coverage.

macOS `lsof`/PKTAP, Windows socket-table observations and FreeBSD observations have different limits; non-Linux process identities are unverified. PKTAP hints cannot overwrite verified ownership. Polling can miss short-lived connections and stale observations must not become current owners.

The [attribution evidence model](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/attribution.md) defines identity, freshness, coverage denominators and controlled results. See [[Permissions]] and [[Platform Support]] for availability. Do not interpret unknown ownership as benign traffic.
