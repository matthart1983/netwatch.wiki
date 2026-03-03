# Network Intelligence

## GeoIP Lookup

- **Source:** `ip-api.com` (free, no API key)
- **Rate limit:** 1 request per 1.4 seconds
- **Data:** Country code, country name, city, organization/AS
- **Cache:** Up to 4096 entries, evicts 25% oldest when full
- **Private IP filter:** Automatically skips RFC1918, loopback, link-local, ULA, multicast
- **Toggle:** `g` key to show/hide geo column

## WHOIS / RDAP Lookup

- **Source:** `rdap.org` (free RDAP endpoint)
- **Rate limit:** 1 request per 2 seconds
- **Data:** Network name, IP range, organization (from vCard), country, description
- **Cache:** Up to 2048 entries
- **Trigger:** `W` key on selected connection or packet

## Reverse DNS

- **Built into PacketCollector** via `DnsCache`
- **Runs in background thread** using `ToSocketAddrs` for reverse resolution
- **Cache:** Up to 4096 entries with Pending dedup
