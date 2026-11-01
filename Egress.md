# Egress

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Egress.md). Development-only behavior is labeled unreleased.

Open Egress with `0` in the full view. It learns observed process destinations and compares them with a policy you promote. Review the proposed policy before treating observed traffic as intended behavior.

See the [workflow and keys](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#egress-policy-linter) for learning, promotion and export. Attribution confidence and capture coverage constrain these records; unknown or missed traffic is not proof that no connection occurred.

Egress linting reports policy drift; it is not a firewall enforcement guarantee. See [[eBPF Process Attribution]] and [[Configuration and Privacy]].

## Egress policy linter

A linter for your machine's outbound traffic: declare what each process is *meant* to
talk to, and NetWatch warns when reality drifts. It warns, it never blocks — the
read-only invariant holds.

The loop is **observe → promote → warn**:

1. **Observe** — the Egress tab (`0`) learns per-process destination profiles:
   SNI (read from the cleartext TLS/QUIC ClientHello — no decryption needed),
   ASN organization, and port. The learned baseline **persists across
   restarts** (`<state_dir>/netwatch/egress-profiles.json`; saved once a
   minute and at quit) and ages out destinations not seen for 30 days. The
   `First`/`Last` columns show how long each destination has been known —
   the evidence you review before promoting.
2. **Promote** — `Enter` ratifies just the selected process (the status line
   reports what the promotion adds, e.g. `+2 SNI, +1 ports`); `Shift+P`
   ratifies everything observed. Both **merge** into
   `<config_dir>/netwatch/egress-policy.toml` (e.g. `~/.config/netwatch/` on
   Linux) — hand edits, comments, and rules for other processes survive.
   Review before trusting: human ratification is what keeps a compromised
   baseline from being blessed as "normal".
3. **Warn** — flows that fall outside a process's declared allowlist raise a
   `PolicyViolation` alert naming the broken rule. Only processes with a rule are
   checked, so an unlisted process never warns. The re-warn cooldown per flow is
   `egress_violation_cooldown_secs` in config.toml (default 300; 0 = every refresh).
   In `netwatch daemon` the same evaluation runs headless, and violations surface
   as `netwatch_policy_violations_total{process}` on the Prometheus endpoint.

Sharp edges handled for you:

- **ECH**: a flow with Encrypted ClientHello has no readable inner SNI, so a policy
  miss may be "name unreadable" rather than real drift — those rows show `? ech`
  (and the alert says so) instead of a red `✗ drift`.
- **Wildcard suggestions**: when ≥3 subdomains of one apex accumulate in a rule,
  promotion writes a `# suggestion: *.apex.tld would cover N entries` comment above
  the rule. It never collapses silently — widening the allowlist is your call.
- **Policy file trust**: a group- or world-writable `egress-policy.toml` is refused
  with a loud log warning. If anyone but the owner can edit the policy, "warn on
  drift" could be silenced by the very thing drifting. `chmod 644` or stricter.

**Structured export.** Press `e` on the Egress tab to write the attributed
records as **NDJSON** (`netwatch.egress.v1`) — one JSON object per line, preceded
by a `_meta` line naming the schema. Each record is metadata only (process, SNI,
ASN org, IP, port, coarse proto, ECH flag, first/last-seen, count, policy
verdict) — never any payload. This is the ingest contract the managed layer consumes; the
same `policy.toml` the TUI lints with is the file a managed layer would
distribute.

```json
{"_meta":{"schema":"netwatch.egress.v1","records":2}}
{"process":"chrome","sni":"mail.google.com","asn_org":"Google LLC","ip":"142.250.66.101","port":443,"proto":"tls","ech":false,"first_seen":1751600000,"last_seen":1751603600,"count":42,"verdict":"ok"}
```

```toml
# egress-policy.toml
[process.chrome]
allow_sni   = ["*.google.com", "*.gstatic.com"]   # exact or *.wildcard (incl. apex)
allow_ports = [443]

[process.node]
allow_asn = ["Cloudflare, Inc."]                  # fallback when a flow has no SNI
allow_ip  = ["203.0.113.9"]                        # for a raw-IP dest with no name at all
```

`allow_asn` matches the organisation name in the ASN database you load, so a name from another
database does not carry over: MaxMind's `CLOUDFLARENET` is DB-IP's `Cloudflare, Inc.`.

Rules are expressed in terms a firewall can't write — `process → {SNI, ASN, IP, port}` —
because the flow already carries the owning process (eBPF/proc attribution) and the
destination name (DPI). A flow is allowed if **any** declared dimension matches, so a
promoted baseline admits all of its own destinations: named ones match by SNI/ASN, and a
nameless raw-IP destination matches by IP (without `allow_ip` it would drift against the
very rule it was promoted into, once a sibling destination made the rule name-restricted).
Edit the file by hand freely; it reloads on startup.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#egress-policy-linter)._
