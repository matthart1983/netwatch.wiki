# Display filters

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Display-Filters.md). Development-only behavior is labeled unreleased.

Use `/` on Packets to filter retained packets. Capture continues independently. Examples include `tcp and port 443`, `app:tls`, `sni:example.com` and `decrypted:true`.

See the [filter grammar and examples](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#display-filters) for operators, metadata matching and supported syntax. A missing metadata match may reflect an incomplete or unsupported decode.

BPF capture filters are separate: they limit packets before NetWatch processes them. Set them using the capture controls described in the [Packets key reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#packets).
