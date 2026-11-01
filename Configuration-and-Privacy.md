# Configuration and privacy

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Configuration-and-Privacy.md). Development-only behavior is labeled unreleased.

Use the [configuration reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#configuration) for defaults, allowed values and platform paths. Settings persist when saved; sessions can also retain baselines, uptime and recovery evidence. Exports may contain payloads, addresses and names.

Read [what NetWatch sends](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#what-netwatch-sends-off-this-machine) before enabling or disabling features. Health/startup probes and configured Diagnose targets can send traffic automatically. WHOIS, explicit experiments, traceroute and GeoIP updates have their own triggers. AI and remote ingestion are opt-in.

`third_party_probes = false` disables the named default probes, not all outbound traffic: configured targets, user actions, Insights, remote ingestion and resolver/gateway checks have separate behavior. Local GeoIP lookup does not contact an online lookup service.

See the [outbound inventory](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md#outbound-inventory), [[AI Insights]] and [[Daemon and Metrics]].

## What netwatch sends off this machine

GeoIP lookups read local files, so the GeoIP column sends nothing anywhere. This is what does
leave the host. "Automatically" means in every TUI, `netwatch daemon`, `netwatch diagnose run` and
`netwatch diagnose coverage` session, with nothing to press. The
[threat model](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md#outbound-inventory) lists the same destinations, and a test holds
its default endpoints to the code.

| What | When | Where it goes | What it carries |
|------|------|---------------|-----------------|
| Reference DNS query | Automatically | 1.1.1.1 | A query for `dns.google` |
| Internet reachability | Automatically | 1.1.1.1, with a TCP fallback on port 443 | A probe, no data |
| STUN | Automatically, about once a minute | `stun.l.google.com:19302`, `stun.cloudflare.com:3478` | A binding request, which reveals your public address to them |
| Health probes | Automatically | Your gateway and the configured resolver | ICMP echoes, with TCP connects where those are dropped, and DNS queries |
| Reverse DNS | Automatically, for addresses in this host's own connections | The system resolver | The addresses it looks up |
| Startup trace | Every TUI start, the demo included | 1.1.1.1 | TTL-limited packets |
| Traceroute | Only when you press `T` | The selected peer on Connections or Topology | TTL-limited packets |
| Periodic trace | Only with `diagnose_probes.trace_refresh_secs` set | `diagnose_probes.trace_target` | TTL-limited packets |
| Diagnose targets | With `[[diagnose_targets]]` set: automatically on their schedule (`interval_secs`, default 60 s), and on demand | The hosts you list, and your resolvers for their names | DNS lookups, TCP and TLS handshakes and an HTTP request to the path you set |
| WHOIS | Only when you press `W` | `rdap.org` and the registry it redirects to | On Connections the selected remote address, on Packets the selected packet's two addresses; private ranges are not sent |
| Diagnose experiments | When you start one from Diagnose or with `netwatch diagnose coverage --test`; a test you started can repeat itself | The defaults in the [threat model](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md#outbound-inventory), your resolver and gateway, or what `diagnose_probes` sets | Probes; the upload test sends up to 25 MB of filler |
| GeoIP download | Only when you run `netwatch geoip update` | `download.db-ip.com`, HTTPS only | The file names and dates it asks for, no addresses |
| Insights, opt-in | While `insights_enabled` is on, up to every 15 s | The endpoint you configure, by default Ollama on this machine | Network and packet summaries, with top talkers and DNS names |
| Remote, opt-in | With `--remote` or `NETWATCH_REMOTE_URL` | The URL you give | Interface, health, system and disk metrics, the connection count, and the hostname, OS, kernel, uptime, CPU model and memory size; HTTPS unless you allow otherwise |

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#what-netwatch-sends-off-this-machine)._


## Configuration

NetWatch runs with zero setup — every key below has a working default, and the file doesn't
exist until you write one.

| Platform | Config file |
|----------|-------------|
| Linux | `~/.config/netwatch/config.toml` |
| macOS | `~/Library/Application Support/netwatch/config.toml` |
| Windows | `%APPDATA%\netwatch\config.toml` |

Two ways to write it. From the shell:

```bash
netwatch --generate-config    # writes every key at its default value, then exits
```

Or live in the TUI: `,` opens Settings, `↑`/`↓` moves, `←`/`→` cycles the enum-valued rows
(theme, view, default tab, graph style, graph fade, sandbox, group folding), `Enter` edits
the free-text ones, `S` saves. Most changes apply the moment you make them — `sandbox` is the
exception, because Landlock and dropped capabilities can't be undone inside a running
process, so it takes effect on the next launch.

Both leave out the `[diagnose_thresholds]` table while it holds its defaults, so a later
release can retune them; [DIAGNOSE.md](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/DIAGNOSE.md#thresholds) lists its keys.

A hand-edited file can't cost you the tool: missing keys fall back to their defaults,
out-of-range numbers are clamped, and an unrecognised value falls back rather than refusing
to start.

A file netwatch cannot read or parse is different. If the TOML is broken, or a key has a value
of the wrong type (`refresh_rate_ms = "fast"`), `netwatch` and `netwatch daemon` print the
file, line and column and exit 1 without starting. Running on the defaults instead would
drop every other setting in the file, `sandbox = "strict"` and `record_uptime = false`
included. `diagnose run` exits 3 and `diagnose coverage` exits 1 with the same message.
`netwatch doctor` reports it as `config_invalid` or `config_unreadable` without quoting the
file. Neither `--generate-config` nor Settings overwrites the file. With no file at all, the
defaults apply as before.

### Appearance

| Key | Default | Values | What it does |
|-----|---------|--------|--------------|
| `theme` | `"dark"` | `dark` `terminal` `ocean` `solarized` `dracula` `nord` `sky` `paper` | Color theme. `terminal` is also accepted as `system` or `ansi`. See [Themes](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#themes). |
| `view` | `"full"` | `full` `lite` `dense` | Which view starts. `--view` overrides it for one run; an unknown name falls back to `full`. |
| `default_tab` | `"dashboard"` | `dashboard` `connections` `interfaces` `packets` `stats` `topology` `timeline` `processes` `diagnose` `egress` `insights` | `insights` is a legacy alias for Diagnose. Tab shown on launch in the full view. |
| `graph_style` | `"dots"` | `dots` `bars` | Chart rendering for every sparkline in the app. `dots` is the braille area plot: two samples per cell column and four times the vertical resolution, so a sparkline carries twice the history in the same width. `bars` is solid blocks, for terminals whose font has no braille coverage — there the area plot renders as empty boxes. |
| `graph_fade` | `true` | `true` `false` | The magnitude gradient: every cell is coloured by how high it sits — dim at the baseline, the series colour in the middle, lightened at the peak. It is what makes a filled area read as depth rather than as a block. Under the `terminal` theme it steps from each series colour to its bright palette variant instead of blending, so no colour is invented. |
| `groups_start_collapsed` | `true` | `true` `false` | Whether the grouped tables (Connections, Egress) open folded. Folded answers "what is on this machine" in one glance; `false` is closer to the old flat tables. |
| `confirm_quit` | `false` | `true` `false` | Ask "Quit netwatch?" before `q` quits; `y`, `q` or `Enter` confirms, any other key stays. `Ctrl+C` always quits at once. |

**The plain look**, if braille or colour interpolation is a problem in your terminal:

```toml
graph_style = "bars"
graph_fade  = false
```

`graph_style` governs *every* chart routed through the graph module — the Dashboard's hero
tiles and throughput plot, per-interface sparklines, in-row connection lines, RTT history,
timeline tracks, and Lite's charts. There is one braille renderer behind it, shared with the
Dense view's mirrored plot, so no two graphs in the tool can drift apart in texture or in
colour. The Dense view is the one place that stays braille regardless of the setting: it has
no fallback layout that would fit in blocks.

One asymmetry worth knowing under `bars`. The mirrored half of a shared-axis graph — the
upload series hanging below the Dashboard's zero line — draws at three fill levels rather
than eight. The bottom-anchored eighths (`▁`–`▇`) are all in Unicode's Block Elements range;
their top-anchored counterparts past `▔` and `▀` are in Symbols for Legacy Computing, whose
font coverage is the thing `bars` exists to avoid depending on. The upward half keeps its
full resolution.

### Refresh and capture

| Key | Default | Values | What it does |
|-----|---------|--------|--------------|
| `refresh_rate_ms` | `1000` | 100–5000 | Tick rate in milliseconds. Values outside the range are clamped, not rejected. |
| `capture_interface` | `""` | interface name | Interface to capture on, e.g. `"en0"`. Empty auto-detects. |
| `bpf_filter` | `""` | BPF expression | Capture filter applied at the kernel, e.g. `"tcp port 443"`. Empty captures everything. |
| `packet_follow` | `true` | `true` `false` | Auto-scroll the Packets tab to newest. |
| `timeline_window` | `"5m"` | `1m` `5m` `15m` `30m` `1h` | Timeline tab's default window. |
| `tls_keylog_path` | `""` | file path | NSS keylog file to read session secrets from, for [TLS decryption](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#tls-13--12-decryption). Config-file only — there is no Settings row for it. |

### GeoIP

| Key | Default | Values | What it does |
|-----|---------|--------|--------------|
| `show_geo` | `true` | `true` `false` | Show the GeoIP column in Connections. |
| `geoip_db` | `""` | file path | A City or Country `.mmdb`, DB-IP's or MaxMind's. Empty uses what [`netwatch geoip update`](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#geoip-databases) downloaded, if anything. Lookups never leave this machine. A file over 2 GiB, or anything but a regular file, is reported as unreadable. |
| `geoip_asn_db` | `""` | file path | An ASN `.mmdb`, DB-IP's or MaxMind's, for organisation names. Empty uses what `netwatch geoip update` downloaded, if anything. The same limits apply. |
| `geoip_online` | removed | | Removed in 0.39: it sent peer addresses to a third party in cleartext. A config that sets it still loads, the setting is ignored, and the log says so once per start. The next save from Settings drops it. Run [`netwatch geoip update`](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#geoip-databases) instead. |

### Security

| Key | Default | Values | What it does |
|-----|---------|--------|--------------|
| `sandbox` | `"on"` | `on` `strict` `off` | Sandbox enforcement. `on` is best-effort, `strict` refuses to start if the platform backend can't apply it, `off` skips it. `--no-sandbox` and `--sandbox-strict` override for one run. Applies at next launch. See [the Landlock sandbox](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#landlock-sandbox-linux). |
| `record_uptime` | `true` | `true` `false` | Keep the local log [`netwatch uptime`](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#uptime-report) reports from. Config-file only. |
| `egress_violation_cooldown_secs` | `300` | seconds | How long before the same violating flow — one (process, destination, port) — warns again on egress policy drift. `0` warns on every refresh. Config-file only. |
| `third_party_probes` | `true` | `true` `false` | Send the automatic probes that go to public servers. `false` stops them; see below. Config-file only, read at start. |

`third_party_probes = false` stops four things: STUN to `stun.l.google.com` and
`stun.cloudflare.com`, the `dns.google` cross-check against 1.1.1.1, the internet probe (ICMP,
then TCP 443) to 1.1.1.1, and the trace each TUI start runs to 1.1.1.1. What they measured reads
as not measured, never as failed:

- The internet RTT reads `—`, and Dense shows its target as `off`. Topology's ISP box stays
  empty until you press `T`.
- `netwatch uptime` reports the connection as unknown rather than up. A gateway or DNS outage
  still counts.
- Diagnose coverage shows `dns.hijack_suspect`, `nat.symmetric`, `gateway.unreachable` and
  `tcp.bufferbloat_local` as not measured, and the first three cannot open. Without a probe beyond the gateway, a router that drops
  ICMP and has no open TCP port looks the same as a dead one, so a dead gateway shows up as a
  failing resolver or a down link instead of `gateway.unreachable`.
- `dns.alt_resolver`, `path.internet_tracks_gateway` and `load.idle_vs_loaded`, the three tests
  that ask 1.1.1.1, do not run. `t` on an issue picks another test, and `t` on the
  `tcp.bufferbloat_local` coverage row says why it will not start the load test, which also
  uploads to `speed.cloudflare.com`.

Your configured resolver and gateway are still probed. What else you start yourself still runs:
`T`, `W`, `t` on a coverage row for the experiments or a trace of `trace_target`, and periodic
traces if you set `diagnose_probes.trace_refresh_secs`. `trace_target` defaults to 1.1.1.1, so
change it if you use those.

### Alerts

Under a `[alerts]` table:

```toml
[alerts]
bandwidth_threshold   = 100000000   # bytes/sec; 0 disables
port_scan_threshold   = 20          # distinct ports within the window
port_scan_window_secs = 30          # detection window
```

`port_scan_window_secs` is config-file only; the other two have Settings rows.

### AI Insights

| Key | Default | Values | What it does |
|-----|---------|--------|--------------|
| `insights_enabled` | `false` | `true` `false` | Adds an AI narrative block to the Diagnose tab. Opt-in — see [AI Insights](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#ai-insights). |
| `insights_model` | `"llama3.2"` | model name | Model for the Ollama or cloud endpoint. |
| `insights_endpoint` | `"local"` | `local` or base URL | `local` means `http://localhost:11434`; anything else is used as a base URL. An `http://` URL on another host is marked `cleartext, off-host`; see [AI Insights](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#ai-insights). |

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#configuration)._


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
