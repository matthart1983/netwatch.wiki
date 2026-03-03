# Traceroute

## Architecture

```
TracerouteRunner
  ├── result: Arc<Mutex<TracerouteResult>>
  │     ├── target: String
  │     ├── status: Idle | Running | Done | Error(String)
  │     └── hops: Vec<TracerouteHop>
  └── run(target) → spawns thread → run_traceroute()
```

## Platform Commands

| Platform | Command | Flags |
|----------|---------|-------|
| Linux/macOS | `traceroute` | `-n -q 3 -w 1 -m 30` |
| Windows | `tracert` | `-d -w 1000 -h 30` |

## Hop Data

```rust
TracerouteHop {
    hop_number: u8,
    host: Option<String>,
    ip: Option<String>,
    rtt_ms: Vec<Option<f64>>,  // 3 probes
}
```

## Output Parsing

`parse_traceroute_output()` handles:
- Header line skipping (non-numeric first token)
- All-star hops (no response)
- Mixed star/RTT hops
- IP addresses (with/without parentheses)
- Optional hostname resolution

## UI Integration

- **Connections tab:** Press `T` on selected connection to traceroute remote IP
- **Topology tab:** Press `T` on selected remote host to traceroute
- **Overlay:** Centered modal (70% screen) with hop table, color-coded RTTs (green <10ms, yellow <50ms, orange <100ms, red ≥100ms)
- **Scrollable:** ↑↓ to navigate hops, Esc to close
