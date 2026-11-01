# Configuration and privacy

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Configuration-and-Privacy.md). Development-only behavior is labeled unreleased.

Use the [configuration reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#configuration) for defaults, allowed values and platform paths. Settings persist when saved; sessions can also retain baselines, uptime and recovery evidence. Exports may contain payloads, addresses and names.

Read [what NetWatch sends](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#what-netwatch-sends-off-this-machine) before enabling or disabling features. Health/startup probes and configured Diagnose targets can send traffic automatically. WHOIS, explicit experiments, traceroute and GeoIP updates have their own triggers. AI and remote ingestion are opt-in.

`third_party_probes = false` disables the named default probes, not all outbound traffic: configured targets, user actions, Insights, remote ingestion and resolver/gateway checks have separate behavior. Local GeoIP lookup does not contact an online lookup service.

See the [outbound inventory](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/THREAT-MODEL.md#outbound-inventory), [[AI Insights]] and [[Daemon and Metrics]].
