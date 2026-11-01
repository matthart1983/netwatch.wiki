# JA4 fingerprints

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/JA4-Fingerprinting.md). Development-only behavior is labeled unreleased.

JA4/JA4Q summarize observed TLS/QUIC ClientHello characteristics. Similar stacks can share a fingerprint, and versions/configuration can change it; a match is an investigation clue, not unique process identity or a malware verdict.

Use `ja4:<fingerprint>` in [[Display Filters]]. Missing/incomplete handshakes can prevent fingerprinting; ECH outer metadata does not reveal the hidden destination.

See the [fingerprint reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#threat-hunting-with-ja4) and [[eBPF Process Attribution]] for the separate ownership evidence model.
