# Daemon and metrics

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Daemon-and-Metrics.md). Development-only behavior is labeled unreleased.

`netwatch daemon` runs collectors without the TUI. Remote ingestion is optional; see the [service setup](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/packaging/README.md) and [command reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#command-line).

Prefer the documented environment-variable API key to a command-line argument visible in process listings. HTTPS is required unless explicitly bypassed; bypassing it sends the key and snapshots in cleartext.

Use the [Prometheus guide](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/observability-export.md) for listener configuration, exposed metrics and scrape setup. Restrict listener exposure to the intended monitoring environment. See [runtime lifecycle](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/runtime-lifecycle.md) for shutdown/durable queue behavior and [[Configuration and Privacy]] for disclosure.

## Packaging — netwatch fleet agent

Service definitions for running `netwatch daemon` (the headless agent) as a
long-running service that streams to a netwatch cloud / NetWatch Core backend.

The daemon runs the same collectors as the TUI with no rendering, buffers
snapshots in a durable bounded queue, and flushes that queue on SIGTERM before
exiting.

### Configuration

Both units pass the backend endpoint and API key via environment variables
(`NETWATCH_REMOTE_URL`, `NETWATCH_API_KEY`) rather than CLI flags, so the key
never appears in `ps`. The equivalent manual invocation is:

```sh
NETWATCH_API_KEY=<key> netwatch daemon --remote https://cloud.example.com
```

`--api-key <key>` still works, but it puts the key where any user on the host
can read it with `ps`.

The URL must be `https://`. netwatch refuses an `http://` URL, which would
send the API key in cleartext, unless `--insecure-remote` is also given; for
a unit, that means adding the flag to `ExecStart` or `ProgramArguments`.

### Linux (systemd)

```sh
sudo useradd --system --no-create-home --shell /usr/sbin/nologin netwatch
sudo install -m0755 target/release/netwatch /usr/bin/netwatch
sudo install -d -m0750 -o netwatch -g netwatch /etc/netwatch
printf 'NETWATCH_REMOTE_URL=%s\nNETWATCH_API_KEY=%s\n' \
  "https://cloud.example.com" "<key>" | sudo tee /etc/netwatch/agent.env >/dev/null
sudo chmod 0640 /etc/netwatch/agent.env && sudo chown root:netwatch /etc/netwatch/agent.env
sudo cp packaging/systemd/netwatch.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl enable --now netwatch
journalctl -u netwatch -f
```

The unit runs unprivileged with only `CAP_NET_RAW`, `CAP_BPF`, and
`CAP_PERFMON` (eBPF process attribution needs the latter two). netwatch applies
its own Landlock sandbox on top after startup, and drops `CAP_NET_RAW` from its
threads once capture has opened. The open capture descriptor can still capture
and inject on any interface in the network namespace. The unit grants these
capabilities to its service user, so the binary carries none and can stay 0755:
it needs no `setcap` and no group restriction.

### macOS (launchd)

```sh
sudo install -m0755 target/release/netwatch /usr/local/bin/netwatch
sudo cp packaging/launchd/com.netwatch.agent.plist /Library/LaunchDaemons/
# edit NETWATCH_REMOTE_URL / NETWATCH_API_KEY in the plist, then:
sudo launchctl bootstrap system /Library/LaunchDaemons/com.netwatch.agent.plist
```

macOS uses BPF capture and `lsof` observations; Linux eBPF does not run on macOS.
PKTAP metadata does not establish verified socket ownership. macOS process
identity remains unverified even with elevated capture access; see
[attribution evidence](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/attribution.md).

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/packaging/README.md)._


## Enabling

```sh
# Default endpoint: 127.0.0.1:9464 (the OpenTelemetry Prometheus exporter port)
netwatch daemon --metrics

# Custom bind address
netwatch daemon --metrics-addr 0.0.0.0:9464
# or
NETWATCH_METRICS_ADDR=0.0.0.0:9464 netwatch daemon
```

The endpoint binds to loopback by default — bind to `0.0.0.0` only behind a
trusted network boundary.

- `GET /metrics`  → Prometheus text exposition (format 0.0.4)
- `GET /healthz`  → `200 ok` while the process is alive (k8s liveness / systemd)

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/observability-export.md#enabling)._


## Exposed metrics

| Metric | Type | Notes |
|---|---|---|
| `netwatch_up` | gauge | Always 1 while serving |
| `netwatch_collectors_ok` | gauge | 0 if a collector thread has panicked (alert on this) |
| `netwatch_build_info{version}` | gauge | Agent version label |
| `netwatch_interface_receive_bytes_total{interface}` | counter | Per-interface RX bytes |
| `netwatch_interface_transmit_bytes_total{interface}` | counter | Per-interface TX bytes |
| `netwatch_interface_receive_packets_total{interface}` | counter | RX packets |
| `netwatch_interface_transmit_packets_total{interface}` | counter | TX packets |
| `netwatch_interface_receive_errors_total{interface}` | counter | RX errors |
| `netwatch_interface_transmit_errors_total{interface}` | counter | TX errors |
| `netwatch_interface_receive_drops_total{interface}` | counter | RX drops |
| `netwatch_interface_transmit_drops_total{interface}` | counter | TX drops |
| `netwatch_interface_receive_bytes_per_second{interface}` | gauge | Current RX throughput |
| `netwatch_interface_transmit_bytes_per_second{interface}` | gauge | Current TX throughput |
| `netwatch_gateway_rtt_seconds` | gauge | RTT to default gateway |
| `netwatch_gateway_loss_ratio` | gauge | Gateway packet loss (0–1) |
| `netwatch_dns_rtt_seconds` | gauge | RTT to primary DNS |
| `netwatch_dns_loss_ratio` | gauge | DNS packet loss (0–1) |
| `netwatch_connections` | gauge | Tracked connections |
| `netwatch_tcp_connections{state}` | gauge | TCP connections by state (`time_wait`, `close_wait`) |
| `netwatch_capture_packets_received_total` | counter | Packets libpcap received |
| `netwatch_capture_packets_dropped_total` | counter | Packets libpcap dropped because its kernel buffer was full, plus drops by the interface or driver |
| `netwatch_capture_packets_decoded_total` | counter | Packets netwatch decoded. Frames in a framing it does not decode, listed in Packets as `Raw`, are not counted |
| `netwatch_policy_violations_total{process}` | counter | Egress-policy violations per process (post-cooldown; only processes declared in `egress-policy.toml` can appear, so cardinality stays bounded) |

Names and units follow Prometheus base-unit conventions (`_bytes`, `_seconds`,
`_ratio`, `_total`).

The three capture counters count from when the capture opened, and netwatch
updates them once a second, when it polls libpcap. They have no sample while no capture is
running, for example when the daemon lacks permission to capture, so alert on
`absent(netwatch_capture_packets_received_total)` as well as on a rising
`rate(netwatch_capture_packets_dropped_total[5m])`. libpcap's own counters are
32-bit and wrap after about four billion packets; these are 64-bit and keep
counting.

netwatch decodes Ethernet framing, which libpcap uses for wired and Wi-Fi
interfaces. A Linux `any` capture, a tunnel such as WireGuard, and loopback
on macOS, the BSDs and Windows use other framings: their packets are listed
in Packets as `Raw`, and the decoded count stays at 0. On Linux, libpcap
counts each loopback packet twice, once sent and once received, but hands
netwatch one copy. On `lo` the received count is therefore twice the decoded
count, and an `any` capture counts its loopback traffic twice in the same
way.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/observability-export.md#exposed-metrics)._


## Prometheus scrape config

```yaml
scrape_configs:
  - job_name: netwatch
    static_configs:
      - targets: ["127.0.0.1:9464"]
```

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/observability-export.md#prometheus-scrape-config)._
