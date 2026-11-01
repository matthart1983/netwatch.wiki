# Project overview

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Project-Overview.md). Development-only behavior is labeled unreleased.

Use NetWatch to inspect local traffic, correlate connection observations and investigate connectivity symptoms. Available evidence depends on platform, permissions, capture visibility and retained history.

The full view has ten tabs; lite and dense provide alternative layouts. Diagnose findings and optional AI commentary have different evidence models. Empty findings do not establish network health.

See the [README](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/README.md), [[Tab System]], [[Diagnose and Coverage]] and [[Platform Support]].

## What Ships Today

### Tabs

NetWatch currently exposes these runtime tabs:

| Key | Tab |
| --- | --- |
| `1` | Dashboard |
| `2` | Connections |
| `3` | Interfaces |
| `4` | Packets |
| `5` | Stats |
| `6` | Topology |
| `7` | Timeline |
| `8` | Processes |
| `9` | Diagnose (optional AI commentary below findings) |
| `0` | Egress (destination baselines and policy drift) |

### Primary capabilities

- Interface traffic with rolling sparklines and totals
- Active connections with checked Linux procfs ownership and corroborative eBPF hints; other platforms provide unverified observations (see [attribution](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/attribution.md))
- Network config discovery for gateway, DNS, and hostname
- Health probing for gateway and DNS targets
- Packet capture with 15 L7 classifiers (`src/dpi/`), display filters, BPF filters, bookmarks, PCAPNG and PCAP export
- TLS 1.3 / TLS 1.2 AEAD and QUIC 1-RTT decryption with usable session secrets; JA4/JA4Q fingerprinting (see [support and limits](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#tls-13--12-decryption))
- Threat detection (port scan, beaconing, DNS tunnel) via `network_intel.rs`
- Stream reassembly with text and hex views
- Traceroute and WHOIS/RDAP lookups
- Flight recorder with incident export bundles
- Linux worker entry policy with pinned filesystem grants; privileged capture acceptance remains pending (see [scope](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#landlock-sandbox-linux))
- Optional AI insights via local/cloud Ollama
- Settings overlay with persistent user config

### Supported platforms

Netwatch has Linux, macOS, Windows and FreeBSD backends and release targets. Features differ: Windows capture requires Npcap, kernel TCP metrics are absent on Windows and FreeBSD, and only Linux has a sandbox backend. See the [capability matrix](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/CAPABILITIES.md) for implementation limits; backend presence is not cross-platform runtime validation.

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/ARCHITECTURE.md#what-ships-today)._


## How it works

The intervals below assume the default one-second tick. Platform support is not
feature parity; see the [capability matrix](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/CAPABILITIES.md), including Windows,
and the [Diagnose rule coverage](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/diagnostic-coverage.md).

| Collector | Interval | macOS | Linux |
|-----------|:--------:|-------|-------|
| Interface stats | 1s | `netstat -ib` | `/sys/class/net/*/statistics` |
| Connections | 2s | `lsof` + PKTAP | `/proc/net/tcp` + eBPF kprobe |
| Health probes | Every 5 ticks | Gateway/internet ICMP, DNS queries | Gateway/internet ICMP, DNS queries |
| Packets | Real-time | libpcap (BPF) | libpcap |
| GeoIP | On-demand | Local `.mmdb` files | Local `.mmdb` files |

```
Raw bytes → Ethernet → IPv4/IPv6/ARP → TCP/UDP/ICMP → L7 decoders
                                            ↓
                          Per-flow stream tracking · Handshake timing
                          TLS 1.3 decryption · JA4 · Expert info
```

For the module-level source map and runtime architecture, see [WIKI.md](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/WIKI.md).

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#how-it-works)._
