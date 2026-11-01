# Packet capture engine

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Packet-Capture-Engine.md). Development-only behavior is labeled unreleased.

Capture requires libpcap/BPF or Npcap access and visibility on the selected interface. [[Doctor]] can inspect setup and perform an optional bounded capture-open check.

Capture decodes packets, tracks flows and retains bounded packet/stream history. Display filtering does not change what is captured; BPF capture filtering does. Packet/stream eviction and capture gaps limit later analysis and exports.

See the [capture/export reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#capture-export), [measured retention limits](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/PERFORMANCE.md), [[Stream Reassembly]] and [[Deep Packet Inspection]]. Capture is not a full out-of-order TCP reconstruction engine.
