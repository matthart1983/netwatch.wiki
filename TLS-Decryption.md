# TLS Decryption

NetWatch can decrypt **TLS 1.3 application data** when a cooperating client exports
its session secrets — the same `SSLKEYLOGFILE` mechanism Wireshark uses. It is a
read-only debugging affordance for traffic *you* control. It cannot decrypt
third-party or malware traffic, because that traffic never writes a keylog you can
read.

## How it works

1. You tell NetWatch where the keylog file is (Settings → TLS keylog path, or the
   `tls_keylog_path` config field; the starter config uses `/tmp/sslkeylog.txt`).
2. A cooperating client is launched with `SSLKEYLOGFILE` pointed at the **same**
   file. The client appends its per-session secrets there as it connects.
3. NetWatch watches that file, loads the secrets into an in-memory keylog store,
   and derives per-record AEAD keys via HKDF.
4. Captured TLS 1.3 records that match a known secret are decrypted inline in the
   Packets tab. Filter to just those with `decrypted:true`.

```bash
SSLKEYLOGFILE=/tmp/sslkeylog.txt curl https://example.com
SSLKEYLOGFILE=/tmp/sslkeylog.txt google-chrome   # Chrome, Firefox, Node, etc.
```

## Scope

**Supported cipher suites:**
- `TLS_AES_128_GCM_SHA256`
- `TLS_AES_256_GCM_SHA384`
- `TLS_CHACHA20_POLY1305_SHA256`

**Decrypts:** TLS 1.3 application data after the handshake completes.

**Not in scope:** TLS 1.2, QUIC application data, 0-RTT early data, post-handshake
KeyUpdate, and any active interception. A keylog miss never breaks capture — the
record simply stays opaque.

## Privacy & threat model

The keylog only ever contains secrets the cooperating client chose to export, so
NetWatch can only read what you already could. This is intentional: it makes TLS
decryption a debugging tool for your own clients, not a surveillance capability.
On Linux the [[Sandbox]] further ensures the keylog path is the only secret
material the process can reach.
