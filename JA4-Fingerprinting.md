# JA4 Fingerprinting

NetWatch computes [Foxio **JA4**](https://github.com/FoxIO-LLC/ja4) client
fingerprints for TLS and **JA4Q** for QUIC, from the ClientHello / QUIC Initial.
A JA4 fingerprint summarizes the client's TLS stack — version, cipher list,
extensions, signature algorithms — into a stable string that's the same across
connections from the same software, regardless of destination.

## Why it matters

- **Threat hunting** — malware and tooling often have distinctive TLS stacks.
  Pivot on a fingerprint to find every flow from the same client, even to
  different hosts.
- **Inventory** — see how many distinct client stacks are talking on your network.

## Using it

Every fingerprinted packet can be filtered by its JA4 value in the Packets tab:

```
ja4:t13d1516h2_8daaf6152771_b186095e22b6
```

Combine with other [[Display Filters]] to scope a hunt, e.g.
`ja4:<fp> and !host:trusted.example.com`.

## Related

- [[Deep Packet Inspection]] — the full set of decoders
- [[TLS Decryption]] — reading decrypted application data
