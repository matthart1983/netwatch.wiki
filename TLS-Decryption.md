# TLS and QUIC decryption

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/TLS-Decryption.md). Development-only behavior is labeled unreleased.

With usable session secrets and a supported capture, NetWatch can decrypt TLS 1.3, TLS 1.2 AEAD and QUIC 1-RTT application traffic. HTTP/3 decoding is available over supported decrypted QUIC traffic. Use this for traffic you are authorized to inspect.

Follow the [protected keylog setup and cipher support](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#tls-13--12-decryption). Start capture before the connection; verify that the client's TLS backend actually exports keys. Keylogs and decrypted exports contain sensitive data. Stop their producers and clean up keys after the test.

TLS 1.2 legacy CBC is unsupported. TLS 1.3 observed KeyUpdate is handled, but missed-update recovery and capture gaps have limits; see the [decryptor contract](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/src/dpi/tls_decrypt.rs). v0.39.0 lacks the later split-TCP-ClientHello fix. Missing keys or insufficient handshake data leave traffic opaque.

[[Sandbox]] is defense in depth, not a guarantee that the configured keylog is the only secret reachable by the process. The origin of traffic does not itself determine decryptability.

## TLS 1.3 / 1.2 decryption

NetWatch can decrypt TLS 1.3 **and TLS 1.2** application data (plus QUIC 1-RTT) when a
**cooperating client** exports its session secrets — the same `SSLKEYLOGFILE` mechanism
Wireshark uses. Use it to debug traffic you are authorized to inspect. Decryption
requires usable secrets and a supported, sufficiently complete capture; the origin
of the traffic alone does not determine whether it can be decrypted.

```bash
# 1. Point netwatch at a keylog file: set `tls_keylog_path` in your config
#    (see Configuration). Empty by default — nothing is decrypted until you set it.

# 2. Create a private directory and keylog file (keep this shell open):
keylog_dir=$(mktemp -d)
chmod 700 "$keylog_dir"
(umask 077; touch "$keylog_dir/keys.log")
# Set tls_keylog_path to this exact file, then restart netwatch and start capture.
# Launch a client whose TLS backend supports SSLKEYLOGFILE with the SAME path:
SSLKEYLOGFILE="$keylog_dir/keys.log" curl https://example.com
# When finished, stop the client and netwatch before deleting the keylog:
# rm -r -- "$keylog_dir"

# 3. In the Packets tab, decrypted records render inline. Filter with:
#    decrypted:true
```

Supported cipher suites — **TLS 1.3:** `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`,
`TLS_CHACHA20_POLY1305_SHA256`. **TLS 1.2** (AEAD only, via `CLIENT_RANDOM` keylog lines):
the AES-128/256-GCM and ChaCha20-Poly1305 ECDHE suites; legacy CBC (mac-then-encrypt) suites
are out of scope. NetWatch decrypts application data after the handshake completes, and handles
TLS 1.3 KeyUpdate / post-handshake re-keying. A keylog miss never breaks capture — the record
just stays opaque.

> The ClientHello must be captured **live** — a connection whose handshake predates capture
> is permanently undecryptable. Start capture first, then make the request.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#tls-13--12-decryption)._
