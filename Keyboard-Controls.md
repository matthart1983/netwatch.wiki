# Keyboard Controls

## Global (All Tabs)

| Key | Action |
|-----|--------|
| `1`–`8` | Switch tabs |
| `a` | Request AI analysis |
| `↑` `↓` | Scroll / select |
| `p` | Pause / resume all data collection |
| `r` | Force refresh all data |
| `g` | Toggle GeoIP location display |
| `?` | Show/hide help overlay |
| `q` / `Ctrl+C` | Quit |

## Connections Tab (2)

| Key | Action |
|-----|--------|
| `s` | Cycle sort column (Process → PID → Proto → State → Local → Remote) |
| `Enter` | Jump to Packets tab with auto-filter for selected connection |
| `T` | Traceroute to selected connection's remote IP |
| `W` | WHOIS lookup for selected connection's remote IP |
| `Esc` | Close traceroute overlay |

## Packets Tab (4)

| Key | Action |
|-----|--------|
| `c` | Start / stop packet capture |
| `i` | Cycle capture interface (while stopped) |
| `b` | Set BPF capture filter (while stopped) |
| `/` | Open display filter bar |
| `Esc` | Clear display filter / close stream view |
| `Enter` | Select packet at cursor |
| `s` | Open stream view for selected packet |
| `w` | Export packets to .pcap file |
| `f` | Toggle auto-follow (scroll to newest) |
| `x` | Clear all captured packets |
| `m` | Toggle bookmark on selected packet |
| `n` / `N` | Jump to next / previous bookmark |
| `W` | WHOIS lookup for selected packet's IPs |

## Stream View

| Key | Action |
|-----|--------|
| `Esc` | Close stream view |
| `↑` `↓` | Scroll |
| `→` `←` | Filter to A→B / B→A direction |
| `a` | Show both directions |
| `h` | Toggle hex / text mode |

## Topology Tab (6)

| Key | Action |
|-----|--------|
| `↑` `↓` | Scroll through remote hosts |
| `T` | Traceroute to selected remote host |
| `Enter` | Jump to Connections tab for selected host |
| `Esc` | Close traceroute overlay |

## Timeline Tab (7)

| Key | Action |
|-----|--------|
| `↑` `↓` | Scroll through connections |
| `t` | Cycle time window (1m → 5m → 15m → 30m → 1h) |
| `Enter` | Jump to Connections tab for selected entry |

## Insights Tab (8)

| Key | Action |
|-----|--------|
| `a` | Trigger on-demand AI analysis |
| `↑` `↓` | Scroll insights |
