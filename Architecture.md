# Architecture

NetWatch is a polling TUI organized in layers around a central `App` state object.

```
┌──────────────────────────────────────────────────────────┐
│                      TUI Renderer                         │
│                  (ratatui / crossterm)                    │
│  dashboard · connections · interfaces · packets · stats   │
│  topology · timeline · processes · insights · help · cfg  │
├──────────────────────────────────────────────────────────┤
│                    App State Layer                        │
│        app.rs — aggregation, sorting, filtering           │
├───────┬───────┬───────┬───────┬───────┬──────────────────┤
│Traffic│Conn.  │Config │Health │Packets│ Intel · Incident  │
│       │+eBPF  │       │ ICMP  │ +DPI  │ Geo·Whois·Trace   │
└───────┴───────┴───────┴───────┴───────┴──────────────────┘
   ▲        ▲        ▲       ▲        ▲          ▲
/sys/net  /proc+   ip route ICMP   libpcap    ip-api/rdap
netstat   eBPF /   resolv          + dpi/     MaxMind
          PKTAP                    + keylog
```

## Key design decisions

- **Polling model** — collectors run at staggered tick intervals from the main loop.
- **Thread-per-collector** — blocking work (connections, health, geo, whois,
  traceroute, insights, capture) runs on dedicated threads.
- **`Arc<Mutex/RwLock>` sharing** — cross-thread state; capture uses `AtomicBool`
  start/stop flags.
- **Event-driven input** — a dedicated thread turns crossterm events into
  `AppEvent::Key` / `AppEvent::Tick`.
- **Ephemeral by default** — nothing persists to disk except config, logs, PCAP
  exports, and Flight Recorder bundles.
- **Self-sandboxing (Linux)** — after capture/eBPF setup, capabilities are dropped
  and a Landlock allow-list is enforced. See [[Sandbox]].

## Tick cascade (representative)

| Cadence | Action |
|---------|--------|
| Every tick (~1s) | Traffic rates |
| Every 2 ticks | Connections + timeline |
| Every 5 ticks | Health probes |
| Every 10 ticks | Interface info + config |
| Every 15s | Submit snapshot to Insights (when enabled) |
| Independent thread | Packet capture, when started |

## Cross-tab navigation

- **Connections → Packets** (`Enter`): builds a display filter for the selected flow
- **Topology / Timeline → Connections** (`Enter`): filters by remote IP
- **Connections / Topology → Traceroute** (`T`): overlay for the selected host
