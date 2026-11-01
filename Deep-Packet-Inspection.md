# Deep packet inspection

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Deep-Packet-Inspection.md). Development-only behavior is labeled unreleased.

NetWatch parses application metadata where the captured bytes and protocol implementation allow it. Classifiers, lower-layer parsers, decryption and HTTP/3 decoding are different capabilities; adding their names together produces a misleading protocol count.

The [protocol table](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#protocol-decoders) is the maintained support list. DNS-over-TCP is not classified; DoT/DoH surface at the TLS layer. Encrypted application data needs supported session secrets; ECH can hide the real destination name.

See [[Stream Reassembly]], [[TLS Decryption]], [[JA4 Fingerprinting]] and [[Display Filters]]. Partial capture can mean partial metadata, not proof that the protocol or destination is absent.
