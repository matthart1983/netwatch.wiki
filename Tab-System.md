# Tab System

NetWatch has **9 tabs**, switched with number keys `1`–`9`. The `Tab` enum is
defined in `app.rs`; the render dispatch calls the matching `ui::*::render()`.

| # | Tab | File | Description |
|---|-----|------|-------------|
| 1 | Dashboard | `ui/dashboard.rs` | At-a-glance: interfaces, bandwidth, top connections, health, heatmap |
| 2 | Connections | `ui/connections.rs` | Sortable table of active sockets with process attribution + GeoIP |
| 3 | Interfaces | `ui/interfaces.rs` | Per-interface detail: IPs, MAC, MTU, stats, sparklines |
| 4 | Packets | `ui/packets.rs` | Live capture with deep protocol inspection + TLS decryption |
| 5 | Stats | `ui/stats.rs` | Protocol hierarchy + TCP handshake latency histogram |
| 6 | Topology | `ui/topology.rs` | ASCII network map with health indicators + traceroute |
| 7 | Timeline | `ui/timeline.rs` | Gantt chart of connection lifetimes; network-intel alerts |
| 8 | Processes | `ui/processes.rs` | Per-process bandwidth ranking with RX/TX rates and totals |
| 9 | Insights | `ui/insights.rs` | *(opt-in)* AI-powered network analysis via Ollama |

## Dashboard (1)
Composite view: tab bar/clock, interface table, aggregate bandwidth sparklines,
top connections, gateway/DNS health, latency heatmap, footer hints.

## Connections (2)
Sortable, scrollable table: Process, PID, Proto, State, Local, Remote (+ optional
GeoIP). State-based coloring, sort indicator, traceroute overlay, jump-to-Packets.
The header shows the active attribution source (`ebpf`/`pktap`/`lsof`).

## Interfaces (3)
IPv4/IPv6, MAC, MTU, total RX/TX bytes/packets/errors/drops, per-interface sparklines.

## Packets (4)
The richest tab: packet list with expert severity + protocol coloring, layer-by-layer
detail pane, hex/ASCII dump, stream-view overlay, display + BPF filter bars, status
bar. See [[Packet Capture Engine]], [[Deep Packet Inspection]], [[TLS Decryption]].

## Stats (5)
Protocol hierarchy table (count, bytes, %, distribution bar) and TCP handshake
histogram with min/avg/median/p95/max.

## Topology (6)
ASCII map: infrastructure nodes (gateway/DNS) with health dots, local machine,
remote hosts by connection count, traceroute overlay.

## Timeline (7)
Gantt-style connection timeline color-coded by state, adjustable windows
(1m/5m/15m/30m/1h). Network-intelligence alerts land here.

## Processes (8)
Per-process bandwidth ranking: live RX/TX rates, totals, connection counts.
Export to JSON/CSV with `e`.

## Insights (9)
Opt-in AI analysis. Status-dependent rendering (Idle/Analyzing/Available/Error/
Unavailable), scrollable timestamped insights, Ollama setup hints when unavailable.
See [[AI Insights]].
