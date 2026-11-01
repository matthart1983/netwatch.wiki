# Egress

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Egress.md). Development-only behavior is labeled unreleased.

Open Egress with `0` in the full view. It learns observed process destinations and compares them with a policy you promote. Review the proposed policy before treating observed traffic as intended behavior.

See the [workflow and keys](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#egress-policy-linter) for learning, promotion and export. Attribution confidence and capture coverage constrain these records; unknown or missed traffic is not proof that no connection occurred.

Egress linting reports policy drift; it is not a firewall enforcement guarantee. See [[eBPF Process Attribution]] and [[Configuration and Privacy]].
