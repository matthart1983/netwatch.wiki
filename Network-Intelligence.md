# Network intelligence

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Network-Intelligence.md). Development-only behavior is labeled unreleased.

Traffic heuristics can flag scans, beaconing, DNS tunneling and bandwidth thresholds. These are investigative signals, distinct from verified process ownership and Diagnose's evidence contracts. See the [reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#network-intelligence).

GeoIP lookups read local databases. In v0.39.0 the old online `ip-api.com` fallback was removed; `geoip_online` is ignored for compatibility. Run `netwatch geoip update` explicitly to download DB-IP data; lookup addresses are not sent by that update. See [GeoIP setup](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#geoip-databases).

WHOIS/RDAP and reverse DNS have different network behavior. `W` requests WHOIS for selected addresses; the [outbound inventory](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md#outbound-inventory) states destinations, disclosed data and automatic versus explicit triggers. See [[Configuration and Privacy]].

## Network intelligence

NetWatch watches your traffic for trouble and raises color-coded alerts (visible in the
Timeline tab) without any setup:

- **Port-scan detection** — many distinct destination ports from one source in a short window (default: 20 ports / 30s).
- **Beaconing detection** — regular-interval outbound connections with low jitter, C2-style (default: ≥5 samples, jitter < 15%).
- **DNS-tunnel detection** — high-volume unique subdomains or abnormally long query names.
- **Bandwidth alerts** — configurable per-interface thresholds.

A **critical** alert automatically freezes an armed Flight Recorder, so the evidence is
captured before you even look.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#network-intelligence)._


## GeoIP databases

`netwatch geoip update` downloads DB-IP's free Country and ASN databases, which fill the GeoIP
column and the organisation names. `--city` adds the City database, and later runs keep it up to
date. That is a 60 MB download, and a session holds its 127 MB in memory, against 8 MB for Country.

```
$ netwatch geoip update
updated /home/you/.cache/netwatch/geoip/dbip-country-lite.mmdb (DBIP-Country-Lite, built 2026-10-01)
updated /home/you/.cache/netwatch/geoip/dbip-asn-lite.mmdb (DBIP-ASN-Lite (compat=GeoLite2-ASN), built 2026-10-01)
IP geolocation by DB-IP (https://db-ip.com), CC BY 4.0
restart netwatch to load it
```

A file the server has nothing newer for is reported as `already current`. The command exits 0 when
every file is up to date and 1 otherwise, and a file it could not replace stays as it was. It runs
only when you run it. Nothing refreshes the files on its own, and `netwatch doctor` reports
`geoip_db` as `degraded` (`db_stale`) once a loaded database is over 60 days old.

An empty `geoip_db` or `geoip_asn_db` uses these files, City ahead of Country, and a path in the
config wins. Run the command as the user who runs netwatch: the files live in that user's cache
directory and only that user can read them. It refuses a cache directory whose path is not valid
UTF-8, because netwatch could not load a database saved there.

The command name, `--city` and the exit codes are stable. The data source and the file location may
change between releases, so a script should ask `netwatch doctor --json` what loaded rather than
look for a file name. On Linux the download is read on a worker thread that cannot open TCP
connections from Linux 6.7 on; see the [threat model](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/THREAT-MODEL.md).

IP geolocation by DB-IP (https://db-ip.com), CC BY 4.0. Settings and `netwatch doctor` show that
line whenever a loaded database says it is DB-IP's, wherever the file came from.

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#geoip-databases)._
