# Packet expert information

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Expert-Info-and-Coloring.md). Development-only behavior is labeled unreleased.

Packet colors and expert markers summarize protocol observations, such as resets, DNS errors or handshake messages. They are packet-level heuristics, not a diagnosis that a host is compromised or that a connection failed.

The [packet collector source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/src/collectors/packets) owns classification and the [packet UI](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/src/ui/packets.rs) renders it. Avoid relying on a copied severity/color table across versions or themes.

Use [[Diagnose and Coverage]] for findings supported by diagnostic rules, and retain surrounding traffic when investigating an individual marker.
