# JA4 fingerprints

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/JA4-Fingerprinting.md). Development-only behavior is labeled unreleased.

JA4/JA4Q summarize observed TLS/QUIC ClientHello characteristics. Similar stacks can share a fingerprint, and versions/configuration can change it; a match is an investigation clue, not unique process identity or a malware verdict.

Use `ja4:<fingerprint>` in [[Display Filters]]. Missing/incomplete handshakes can prevent fingerprinting; ECH outer metadata does not reveal the hidden destination.

See the [fingerprint reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#threat-hunting-with-ja4) and [[eBPF Process Attribution]] for the separate ownership evidence model.

## Investigate a fingerprint

1. Start capture before the connection's handshake.
2. Find a TLS/QUIC packet with a decoded ClientHello and inspect its fingerprint.
3. Copy the actual observed value into `ja4:<value>` in the display filter.
4. Compare destinations, times and available process evidence across matches.
5. Validate any hypothesis against other evidence before labeling software or traffic.

A shared TLS library can make unrelated applications look alike. A single
application can produce different fingerprints after an update or configuration
change. The database label is a hint, not a verified executable identity.

## Why a fingerprint might be absent

- Capture began after the handshake or missed required packets.
- The link framing or protocol path was not decoded.
- The ClientHello exceeds the release's supported reconstruction behavior.
- ECH obscures information needed for the interpretation you want to make.

v0.39.0 lacks the later contiguous split-TCP-ClientHello fix. Turning on decryption
does not recover a handshake that NetWatch never captured or could not parse.

## Threat hunting with JA4

Supported, sufficiently complete TLS ClientHello and QUIC Initial observations are fingerprinted with the
[Foxio JA4](https://github.com/FoxIO-LLC/ja4) spec, with RFC 8701 GREASE filtering. A JA4
fingerprint can help group similar TLS stacks. It is not a unique application identity:
different programs can share a fingerprint, and configuration/version changes can alter it.
Incomplete handshakes may yield no fingerprint; an ECH outer name is not the hidden destination.
Use a fingerprint to investigate matching observed flows:

```
ja4:t13d1516h2_8daaf6152771_b186095e22b6
```

NetWatch ships the FoxIO BSD-3 lookup database and lets you overlay your own entries via JSON.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#threat-hunting-with-ja4)._
