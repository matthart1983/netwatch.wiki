# Traceroute

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Traceroute.md). Development-only behavior is labeled unreleased.

Press `T` on a selected connection or topology host to start an explicit trace. Traceroute sends probes; no response can reflect filtering and does not by itself establish a failed destination.

Linux prefers a native UDP/TTL path; Windows has a native ICMP API path. Subprocess fallbacks and macOS use depend on platform and target support. Installing a `traceroute` command or running as root is not the universal first fix.

See the [implementation](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/src/collectors/traceroute.rs), [[Doctor]] and [outbound inventory](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/THREAT-MODEL.md#outbound-inventory). Startup traces and configured diagnostic traces have separate triggers and controls.
