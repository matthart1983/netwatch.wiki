# Module reference

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Module-Reference.md). Development-only behavior is labeled unreleased.

Use the [source tree](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src) and [architecture guide](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/ARCHITECTURE.md) for current modules.

- `src/app.rs`: application state and input dispatch.
- `src/collectors/`: measurements, capture and enrichment.
- `src/dpi/`: protocol parsing and decryption.
- `src/diagnose/`: diagnostic evidence, rules and experiments.
- `src/platform/`, `src/sandbox/`, `src/ebpf/`: platform interfaces and policy boundaries.
- `src/ui/`: rendering; `src/config.rs`: configuration.

See [[Build System]] and [[Testing]]. Copied struct definitions and line counts are not maintained here.

## Source Map

### App and state

- `src/main.rs` initializes the terminal and handles `--generate-config`
- `src/app.rs` owns runtime state, tab switching, key handling, and tick updates
- `src/event.rs` turns crossterm input into `AppEvent`s
- `src/config.rs` defines persistent config serialization and mapping into runtime enums
- `src/theme.rs` defines the built-in themes

### Collectors

- `src/collectors/traffic.rs` tracks per-interface rates and totals
- `src/collectors/connections.rs` resolves sockets, process names, exports, and timeline state
- `src/collectors/config.rs` discovers gateway, DNS servers, and hostname
- `src/collectors/health.rs` performs gateway and DNS probe collection
- `src/collectors/packets/` owns capture, decode orchestration, the filter DSL, dns cache, and PCAP export
- `src/dpi/` holds the 15 L7 classifiers plus `tls_decrypt.rs` (SSLKEYLOGFILE) and `ja4.rs`
- `src/ebpf/` holds the Linux kprobe connection tracker (process attribution)
- `src/sandbox/` implements the Landlock filesystem + capability sandbox
- `src/collectors/process_bandwidth.rs` ranks processes by RX/TX activity
- `src/collectors/traceroute.rs` runs traceroute jobs for overlays
- `src/collectors/whois.rs` performs WHOIS/RDAP lookups
- `src/collectors/geo.rs` resolves GeoIP data from local `.mmdb` databases
- `src/geoip_update.rs` downloads those databases when asked
- `src/collectors/network_intel.rs` generates alert events used by the dashboard and recorder
- `src/collectors/incident.rs` manages the rolling flight recorder window and bundle export
- `src/collectors/insights.rs` builds network snapshots for the optional Ollama analysis

### UI

- `src/ui/dashboard.rs`
- `src/ui/connections.rs`
- `src/ui/interfaces.rs`
- `src/ui/packets.rs`
- `src/ui/stats.rs`
- `src/ui/topology.rs`
- `src/ui/timeline.rs`
- `src/ui/processes.rs`
- `src/ui/diagnose.rs` (including AI commentary)
- `src/ui/egress.rs`
- `src/ui/help.rs`
- `src/ui/settings.rs`
- `src/ui/widgets.rs`

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/ARCHITECTURE.md#source-map)._


## Adding a new collector

Collectors live in `src/collectors/`. Separate preparation from starting work,
use the runtime's managed worker/policy entry mechanism, and register resource
ownership and shutdown behavior. Do not copy an unmanaged infinite thread into
`new()`; static commands such as doctor must not accidentally start collectors.

Use an existing collector with matching I/O and lifecycle needs as a template.
Define cancellation, deadlines, bounded buffers, error reporting and permitted
filesystem/network access before integrating it. Update the
[runtime inventory](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/runtime-lifecycle.md), [threat model](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md)
and [outbound inventory](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md#outbound-inventory) when applicable.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/CONTRIBUTING.md#adding-a-new-collector)._
