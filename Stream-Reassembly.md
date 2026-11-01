# Stream tracking and reassembly

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Stream-Reassembly.md). Development-only behavior is labeled unreleased.

Stream tracking groups bidirectional flows and retains payloads for inspection. It does not guarantee complete TCP reconstruction or recovery from capture gaps. Press `s` on a packet for the stream view; use the [key reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#stream-view).

Retention has per-stream limits, a stream-count limit and a global stream budget: one eighth of detected host memory, capped at 256 MiB (the cap is used when memory is unknown). The packet ring has a separate 32 MiB byte budget. These are not total process RSS limits. See [PERFORMANCE](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/PERFORMANCE.md) and the [tracker](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/src/collectors/packets/mod.rs).

v0.39.0 does not include the subsequent split-TCP-ClientHello fix. That development improvement still does not handle out-of-order segments or a ClientHello split across TLS records. See [release distinctions](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#deep-packet-inspection).
