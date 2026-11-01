# TLS and QUIC decryption

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/TLS-Decryption.md). Development-only behavior is labeled unreleased.

With usable session secrets and a supported capture, NetWatch can decrypt TLS 1.3, TLS 1.2 AEAD and QUIC 1-RTT application traffic. HTTP/3 decoding is available over supported decrypted QUIC traffic. Use this for traffic you are authorized to inspect.

Follow the [protected keylog setup and cipher support](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#tls-13--12-decryption). Start capture before the connection; verify that the client's TLS backend actually exports keys. Keylogs and decrypted exports contain sensitive data. Stop their producers and clean up keys after the test.

TLS 1.2 legacy CBC is unsupported. TLS 1.3 observed KeyUpdate is handled, but missed-update recovery and capture gaps have limits; see the [decryptor contract](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/src/dpi/tls_decrypt.rs). v0.39.0 lacks the later split-TCP-ClientHello fix. Missing keys or insufficient handshake data leave traffic opaque.

[[Sandbox]] is defense in depth, not a guarantee that the configured keylog is the only secret reachable by the process. The origin of traffic does not itself determine decryptability.
