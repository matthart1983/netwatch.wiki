# Architecture

NetWatch follows a clean three-layer architecture:

```
┌──────────────────────────────────────────────────┐
│                   TUI Renderer                   │
│              (ratatui / crossterm)                │
│   dashboard │ connections │ interfaces │ packets  │
│   stats │ topology │ timeline │ insights │ help   │
├──────────────────────────────────────────────────┤
│                  App State Layer                  │
│         (aggregation, sorting, filtering)         │
│              app.rs — central hub                 │
├────────┬────────┬────────┬────────┬──────────────┤
│Traffic │Connect │Config  │Health  │ Packets      │
│Collect │Collect │Collect │Prober  │ Collector    │
├────────┴────────┴────────┴────────┤              │
│  GeoIP │ Whois │ Insights │ Trace │              │
└────────┴────────┴──────────┴──────┴──────────────┘
    ▲         ▲         ▲         ▲         ▲
/sys/class  ss/lsof   ip route   ICMP    libpcap
/proc/net   netstat   resolv.conf ping    BPF
```

## Key Design Decisions

- **Polling model:** Collectors poll at different intervals (1s for traffic, 2s for connections, 5s for health, 10s for config/interface info) via tick counting in the main event loop
- **Thread-per-collector:** CPU-intensive or blocking operations (connections, health, geo, whois, traceroute, insights) spawn dedicated OS threads using `std::thread`
- **Arc&lt;Mutex&gt; sharing:** Cross-thread state is shared via `Arc<Mutex<T>>` or `Arc<RwLock<T>>`
- **Event-driven:** A dedicated OS thread polls `crossterm::event` and sends `AppEvent::Key` or `AppEvent::Tick` through a `tokio::mpsc` channel
- **No persistent state:** All data is ephemeral — nothing is written to disk except optional PCAP exports

## Data Flow

### Main Event Loop

```
┌────────────┐     AppEvent::Tick (1s)      ┌──────────┐
│ EventHandler│ ──────────────────────────── │ app.tick()│
│  (OS thread)│                              └──────┬───┘
│             │     AppEvent::Key            ┌──────▼───────────┐
│  polls      │ ──────────────────────────── │ Key handler       │
│  crossterm  │                              │ (match on tab +   │
│  every 1s   │                              │  key combination) │
└────────────┘                              └──────┬───────────┘
                                                    │
                                             ┌──────▼───────┐
                                             │ terminal.draw │
                                             │ (ratatui)     │
                                             └──────────────┘
```

### Tick Cascade

| Tick Count | Action | Collector |
|-----------|--------|-----------|
| Every 1 | `traffic.update()` | TrafficCollector |
| Every 2 | `connection_collector.update()` | ConnectionCollector |
| Every 2 | `connection_timeline.update()` | ConnectionTimeline |
| Every 5 | `health_prober.probe()` | HealthProber |
| Every 10 | `platform::collect_interface_info()` | Platform |
| Every 10 | `config_collector.update()` | ConfigCollector |
| Every 15 | Submit NetworkSnapshot to InsightsCollector | InsightsCollector |

### Cross-Tab Navigation

Several tabs support jumping to related views:
- **Connections → Packets:** `Enter` builds a display filter matching the selected connection and switches to Packets tab
- **Topology → Connections:** `Enter` filters connections by the selected remote host's IP
- **Timeline → Connections:** `Enter` filters by the selected entry's remote IP
- **Connections → Traceroute:** `T` opens traceroute overlay for selected connection's remote IP
- **Topology → Traceroute:** `T` opens traceroute overlay for selected remote host
