# Module Reference

## Entry Point & App Core

### `src/main.rs` (34 lines)

The binary entry point. Sets up the terminal (raw mode, alternate screen, mouse capture), creates a `CrosstermBackend`, runs `app::run()`, then restores the terminal on exit.

### `src/lib.rs` (5 lines)

Library crate root. Exports all public modules: `app`, `collectors`, `event`, `platform`, `ui`.

### `src/app.rs` (867 lines)

The central nervous system of NetWatch. Contains:

- **`Tab` enum** — 8 variants: `Dashboard`, `Connections`, `Interfaces`, `Packets`, `Stats`, `Topology`, `Timeline`, `Insights`
- **`TimelineWindow` enum** — 5 time window sizes: 1m, 5m, 15m, 30m, 1h
- **`StreamDirectionFilter` enum** — `Both`, `AtoB`, `BtoA`
- **`App` struct** — Holds all application state (9 collectors, UI state, tick counters)
- **`App::new()`** — Initializes all collectors, picks the best default capture interface
- **`App::tick()`** — Called every ~1s; updates traffic, connections, health, config, timeline, insights
- **`run()`** — The main event loop processing Key and Tick events

### `src/event.rs` (46 lines)

- **`AppEvent`** — `Key(KeyEvent)` or `Tick`
- **`EventHandler`** — Spawns a dedicated OS thread that polls terminal events at 1000ms intervals

## Collectors (Data Layer)

### `src/collectors/traffic.rs` (104 lines)

Polls interface RX/TX byte counters and computes rates. Maintains 60-sample sparkline history per interface. Updates every tick (1s).

### `src/collectors/connections.rs` (521 lines)

Enumerates active network sockets with process attribution. Platform-specific: `lsof` (macOS), `ss` (Linux), `netstat` (Windows). Includes `ConnectionTimeline` for tracking connection lifetimes (max 2000 tracked). Updates every 2s.

### `src/collectors/config.rs` (142 lines)

Discovers gateway, DNS servers, and hostname. Platform-specific commands for each. Updates every 10s.

### `src/collectors/health.rs` (268 lines)

ICMP ping probes to gateway and DNS. Parses ping output across all platforms. Maintains 60-sample RTT history. Updates every 5s. Requires root/sudo.

### `src/collectors/packets.rs` (2,133 lines) — *Largest file*

Live packet capture with deep protocol decoding (DNS, TLS, HTTP, ICMP, ARP, DHCP, NTP, mDNS), stream tracking, TCP handshake timing, expert classification, reverse DNS, and PCAP export. Max 5000 packets buffered.

### `src/collectors/geo.rs` (209 lines)

Background GeoIP lookups via ip-api.com. Rate-limited (1.4s), cached (4096 entries), skips private IPs.

### `src/collectors/whois.rs` (209 lines)

On-demand RDAP WHOIS lookups via rdap.org. Rate-limited (2s), cached (2048 entries).

### `src/collectors/insights.rs` (533 lines)

AI-powered network analysis via local Ollama. Builds NetworkSnapshot from last 500 packets, sends to llama3.2 every 15s.

### `src/collectors/traceroute.rs` (229 lines)

Built-in traceroute using `traceroute` (Unix) or `tracert` (Windows). Parses hop data with RTT values.

## UI (Presentation Layer)

All UI modules follow the pattern: `render(f: &mut Frame, app: &App, area: Rect)`.

### `src/ui/dashboard.rs` (481 lines)
Composite view: interface table, bandwidth sparklines, top connections, health, latency heatmap.

### `src/ui/connections.rs` (356 lines)
Sortable connection table with GeoIP, traceroute overlay.

### `src/ui/interfaces.rs` (216 lines)
Per-interface detail: IPs, MAC, MTU, stats, sparklines.

### `src/ui/packets.rs` (755 lines)
Packet capture UI: packet list, detail pane, hex dump, stream view, filter bars.

### `src/ui/stats.rs` (323 lines)
Protocol hierarchy table and handshake latency histogram.

### `src/ui/topology.rs` (611 lines)
ASCII network topology map with health indicators and traceroute overlay.

### `src/ui/timeline.rs` (295 lines)
Gantt-style connection timeline with adjustable time windows.

### `src/ui/insights.rs` (197 lines)
AI insights display with status states and scrollable insight list.

### `src/ui/help.rs` (189 lines)
Scrollable help overlay with keybinding reference, filter syntax, expert legend.

### `src/ui/widgets.rs` (23 lines)
`format_bytes_rate()` and `format_bytes_total()` utilities.

## Platform Abstraction

### `src/platform/mod.rs` (61 lines)
Shared types (`InterfaceStats`, `InterfaceInfo`) and platform dispatch.

### `src/platform/linux.rs` (113 lines)
Reads `/sys/class/net` and `ip addr show`.

### `src/platform/macos.rs` (105 lines)
Parses `netstat -ib` and `ifconfig`.

### `src/platform/windows.rs` (262 lines)
PowerShell stats, `ipconfig /all`, `netsh` for MTU, NPF device name mapping.
