# Network Intelligence

NetWatch combines two things under "network intelligence": **threat detection** that
watches your live traffic for trouble, and **enrichment** that adds context (GeoIP,
WHOIS, reverse DNS) to addresses. Detection logic lives in
`src/collectors/network_intel.rs`.

## Threat detection

Runs in the background with no setup. Alerts are color-coded and surface in the
Timeline tab; a **critical** alert automatically freezes an armed Flight Recorder so
the evidence is captured before you even look.

| Detector | Fires on |
|----------|----------|
| **Port scan** | Many distinct destination ports from one source in a short window |
| **Beaconing** | Regular-interval outbound connections with low jitter (C2-style) |
| **DNS tunnel** | High-volume unique subdomains or abnormally long query names |
| **Bandwidth** | Per-interface rate crossing a configurable threshold |

Thresholds are tunable in Settings (`,`). Alert history is bounded and included in
exported [Flight Recorder](https://github.com/matthart1983/netwatch#flight-recorder)
incident bundles (`alerts.json`).

## Enrichment

### GeoIP
- **Source:** MaxMind `.mmdb` (offline, if configured) or `ip-api.com` fallback
- **Data:** country, city, organization/AS
- **Cache:** up to 4096 entries; skips private/loopback/link-local IPs
- **Toggle:** `g` in the Connections tab

### WHOIS / RDAP
- **Source:** `rdap.org`
- **Data:** network name, IP range, organization, country
- **Trigger:** `W` on a selected connection or packet

### Reverse DNS
- Background resolution via the packet collector's DNS cache (up to 4096 entries,
  with pending dedup), feeding the `host:` display filter.
