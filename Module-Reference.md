# Module Reference

A map of the current `src/` tree (v0.24.0). Line counts are intentionally omitted
to avoid drift; this is a where-things-live guide.

## App core

| Path | Role |
|------|------|
| `src/main.rs` | Entry point; terminal setup, `--generate-config`, CLI flags |
| `src/lib.rs` | Library root; module exports |
| `src/app.rs` | Central state, the `Tab` enum (9 tabs), tick cascade, key handling, render dispatch |
| `src/event.rs` | Crossterm → `AppEvent::Key`/`Tick` on a dedicated thread |
| `src/state.rs` | UI state (scroll, filters, overlays, recorder armed/frozen) |
| `src/config.rs` | Persistent config (theme, tabs, GeoIP paths, TLS keylog path, thresholds) |
| `src/theme.rs` | The 5 built-in themes |
| `src/sort.rs` | Connection/column sorting |
| `src/graph.rs` | Sparkline / histogram rendering |
| `src/logging.rs` | File-only structured logging |
| `src/clipboard.rs` | Clipboard helpers |
| `src/remote.rs` | `--remote` metrics streaming |
| `src/sandbox/` | Landlock filesystem + capability sandbox (Linux) — see [[Sandbox]] |

## Collectors (`src/collectors/`)

| Module | Role |
|--------|------|
| `traffic.rs` | Per-interface rates + sparkline history |
| `connections.rs` | Socket enumeration, process attribution, timeline, exports |
| `config.rs` | Gateway / DNS / hostname discovery |
| `health.rs` | Native ICMP probes to gateway/DNS |
| `packets/` | Capture, decode orchestration, filter DSL, dns cache, pcap export |
| `process_bandwidth.rs` | Per-process RX/TX ranking |
| `network_intel.rs` | Threat detection (port scan, beaconing, DNS tunnel, bandwidth) |
| `incident.rs` | Flight Recorder rolling window + bundle export |
| `traceroute.rs` | Native traceroute jobs |
| `whois.rs` | RDAP/WHOIS lookups |
| `geo.rs` | GeoIP via MaxMind `.mmdb` or `ip-api.com` |
| `insights.rs` | Opt-in Ollama analysis |
| `quic.rs` | QUIC flow assembly support |

## Deep packet inspection (`src/dpi/`)

L7 classifiers: `tls.rs`, `tls_decrypt.rs`, `quic.rs`, `http.rs`, `dns.rs`,
`ssh.rs`, `mqtt.rs`, `snmp.rs`, `bittorrent.rs`, `ftp.rs`, `netbios.rs`, `ssdp.rs`,
`stun.rs`, `llmnr.rs`, plus `ja4.rs` / `ja4_db.rs` for fingerprinting. See
[[Deep Packet Inspection]].

## eBPF (`src/ebpf/`, Linux)

`mod.rs`, `conn_tracker.rs` (kprobe connection attribution), `rtt_monitor.rs`. See
[[eBPF Process Attribution]].

## UI (`src/ui/`)

One renderer per tab — `dashboard`, `connections`, `interfaces`, `packets`,
`stats`, `topology`, `timeline`, `processes`, `insights` — plus `help`, `settings`,
and shared `widgets`. All follow `render(f, app, area)`.

## Platform (`src/platform/`)

`mod.rs` (shared types + dispatch), `linux.rs`, `macos.rs`, `pktap.rs` (macOS
per-packet attribution), `windows.rs` (unsupported target; present but not release-tested).
