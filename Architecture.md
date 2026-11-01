# Architecture

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Architecture.md). Development-only behavior is labeled unreleased.

The TUI coordinates collectors and UI state; daemon mode runs collectors without rendering. Capture and other workers can continue independently of UI-driven updates.

Read the [architecture guide](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/ARCHITECTURE.md), [runtime lifecycle](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/runtime-lifecycle.md) and [recovery store](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/recovery-store.md). Sessions can persist baselines, uptime and recovery evidence as well as preferences and exports. They are not wholly ephemeral.

[[Sandbox]] describes the security boundary; [[Configuration and Privacy]] covers outbound behavior.

## Runtime Architecture

NetWatch is structured around a central `App` state object that coordinates collectors, UI state, and input handling.

```text
main.rs
  -> sets up terminal state
  -> runs app::run()

app.rs
  -> owns App state
  -> receives AppEvent::Key / AppEvent::Tick
  -> updates collectors on a polling cadence
  -> dispatches rendering to ui/*

collectors/*
  -> gather traffic, connections, config, health, packets, traceroute, whois,
     GeoIP, process bandwidth, network-intel, and incident data

ui/*
  -> renders each tab plus help, settings, and shared widgets

platform/*
  -> provides OS-specific interface and network helpers
```

### Main update cadence

The main loop is tick-driven.

- Traffic updates every tick
- Connections update every 2 ticks
- Health probes update every 5 ticks
- Interface/config refresh runs every 10 ticks
- Packet capture runs independently on its own capture thread when enabled

### Concurrency model

See the [runtime lifecycle inventory](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/runtime-lifecycle.md) for worker creation,
resource needs, restart/shutdown ownership and the remaining confinement gaps.
Application preparation is separate from explicit worker startup.

- Terminal input is read on a dedicated thread in `event.rs`
- Blocking collectors use background threads so the UI can keep rendering
- Shared state generally uses `Arc<Mutex<T>>`
- Packet capture uses `AtomicBool` flags for start/stop coordination

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/ARCHITECTURE.md#runtime-architecture)._


## Configuration and Persistence

NetWatch is zero-config by default, but it supports persistent preferences.

### Ways to create or update config

- Run `netwatch --generate-config` to write a starter config file without entering the TUI
- Press `,` in the app to open the Settings overlay
- Press `S` in Settings to save changes

### Stored preferences

The persisted config currently includes:

- Theme
- Default tab
- Refresh rate
- Capture interface
- GeoIP visibility
- Timeline window
- Packet follow mode
- BPF filter
- GeoIP database paths
- Bandwidth threshold
- Port-scan threshold

The schema lives in `src/config.rs`. This list is illustrative; the [configuration reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#configuration) owns defaults and allowed values.

Sessions can also persist diagnostic baselines, uptime history and recovery evidence.
See [runtime lifecycle](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/runtime-lifecycle.md), [recovery storage](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/recovery-store.md),
and the [uptime report](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#uptime-report). Capture exports and AI summaries
may contain addresses, names and payload-derived data; see the [outbound inventory](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md#outbound-inventory).

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/ARCHITECTURE.md#configuration-and-persistence)._
