# Tab System

NetWatch has 8 tabs, switched with number keys `1`–`8`:

| # | Tab | File | Description |
|---|-----|------|-------------|
| 1 | Dashboard | `ui/dashboard.rs` | At-a-glance summary: interfaces, bandwidth, top connections, health, heatmap |
| 2 | Connections | `ui/connections.rs` | Full sortable table of all active sockets with process attribution |
| 3 | Interfaces | `ui/interfaces.rs` | Per-interface detail: IPs, MAC, MTU, stats, sparklines |
| 4 | Packets | `ui/packets.rs` | Wireshark-style live capture with protocol inspection |
| 5 | Stats | `ui/stats.rs` | Protocol hierarchy + handshake latency histogram |
| 6 | Topology | `ui/topology.rs` | ASCII network map with health indicators |
| 7 | Timeline | `ui/timeline.rs` | Gantt-chart of connection lifetimes |
| 8 | Insights | `ui/insights.rs` | AI-powered network analysis via Ollama |

The `Tab` enum is defined in `app.rs`. The main render dispatch in `app::run()` calls the appropriate `ui::*::render()` function based on `app.current_tab`.

## Dashboard (Tab 1)

Composite view with 7 vertically-stacked sections:
1. **Header** — Tab bar with active tab highlighted, clock
2. **Interface table** — All interfaces with IP, RX/TX rates, totals, UP/DOWN status
3. **Bandwidth graph** — Aggregate RX/TX sparklines across all active (non-loopback) interfaces, or per-interface sparklines when one is selected
4. **Top connections** — 5 most recent ESTABLISHED connections
5. **Health status** — Gateway/DNS RTT and loss with color coding
6. **Latency heatmap** — Unicode block characters (▁▂▃▄▅▆▇█) color-coded by RTT ratio
7. **Footer** — Keyboard shortcut hints

## Connections (Tab 2)

Sortable, scrollable connection table with:
- 6 columns: Process, PID, Proto, State, Local Address, Remote Address (+ optional Location)
- Sort indicator (▼) on the active sort column
- State-based color coding: Green (ESTABLISHED), Yellow (LISTEN), Red (CLOSE_WAIT/TIME_WAIT)
- GeoIP location column (toggleable with `g`)
- Traceroute overlay support

## Interfaces (Tab 3)

Per-interface detail view showing:
- IPv4/IPv6 addresses, MAC address, MTU
- Total RX/TX bytes, packets, errors, drops
- Individual interface sparklines

## Packets (Tab 4)

The most complex UI tab. Multi-pane layout:
- **Packet list** — Scrollable table with expert severity indicators and protocol coloring
- **Detail pane** — Layer-by-layer protocol decode, GeoIP/Whois, handshake timing
- **Hex/ASCII dump** — Side-by-side raw bytes view
- **Stream view overlay** — TCP/UDP conversation reassembly
- **Filter bar** — Display filter and BPF capture filter inputs
- **Status bar** — Capture state, interface, packet count

## Stats (Tab 5)

Two-section statistics view:
1. **Protocol hierarchy table** — Protocol name, packet count, byte total, percentage, distribution bar
2. **Handshake histogram** — 7 latency buckets with bar chart and min/avg/median/p95/max statistics

## Topology (Tab 6)

ASCII network topology map with three columns:
- **Left:** Infrastructure nodes (Gateway, DNS) with health dots (●/○)
- **Center:** Local machine (hostname, IP, interfaces, bandwidth)
- **Right:** Remote hosts sorted by connection count
- Edge lines with connection counts, traceroute overlay support

## Timeline (Tab 7)

Gantt-style connection timeline:
- Horizontal bars spanning first_seen to last_seen
- Color-coded by state
- Adjustable time windows (1m/5m/15m/30m/1h)

## Insights (Tab 8)

AI insights display:
- Status-dependent rendering (Idle/Analyzing/Available/Error/Unavailable)
- Scrollable list of timestamped insights
- Ollama setup instructions when unavailable
