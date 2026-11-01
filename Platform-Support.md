# Platform support

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Platform-Support.md). Development-only behavior is labeled unreleased.

Linux, macOS, Windows and FreeBSD have backends and release targets. Their capabilities differ. Windows capture requires Npcap; Windows and FreeBSD lack kernel TCP metrics; NetWatch's sandbox backend is Linux-only.

The [capability matrix](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/CAPABILITIES.md) owns feature and platform-tier details. Build success, automated tests, privileged capture acceptance and runtime feature parity are different claims. Pending validation stays pending.

See [[Permissions]], [[Doctor]] and [[eBPF Process Attribution]].
