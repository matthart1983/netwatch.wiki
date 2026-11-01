# Network intelligence

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Network-Intelligence.md). Development-only behavior is labeled unreleased.

Traffic heuristics can flag scans, beaconing, DNS tunneling and bandwidth thresholds. These are investigative signals, distinct from verified process ownership and Diagnose's evidence contracts. See the [reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#network-intelligence).

GeoIP lookups read local databases. In v0.39.0 the old online `ip-api.com` fallback was removed; `geoip_online` is ignored for compatibility. Run `netwatch geoip update` explicitly to download DB-IP data; lookup addresses are not sent by that update. See [GeoIP setup](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#geoip-databases).

WHOIS/RDAP and reverse DNS have different network behavior. `W` requests WHOIS for selected addresses; the [outbound inventory](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/THREAT-MODEL.md#outbound-inventory) states destinations, disclosed data and automatic versus explicit triggers. See [[Configuration and Privacy]].
