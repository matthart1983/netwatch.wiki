# AI Insights

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/AI-Insights.md). Development-only behavior is labeled unreleased.

Insights is off by default and appears inside Diagnose (`9`). Processes is tab `8`. Deterministic findings and remediation guidance do not require a model.

Enable AI Insights in Settings and configure an Ollama-compatible endpoint and an available model. A nonempty retained packet snapshot is needed. See the [complete setup](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/INSIGHTS.md).

Requests include addresses, DNS names, decoded packet summaries and network measurements. A remote endpoint receives those data; plain HTTP off-host is warned about but still sent. A localhost endpoint does not prove local-only inference because its server may forward requests.

Commentary can be wrong or disagree with findings and is not validated against Diagnose issue objects. See [disclosure and limitations](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/INSIGHTS.md#data-sent-to-the-endpoint).
