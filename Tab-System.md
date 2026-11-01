# Tabs and views

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Tab-System.md). Development-only behavior is labeled unreleased.

In the full view: `1` Dashboard, `2` Connections, `3` Interfaces, `4` Packets, `5` Stats, `6` Topology, `7` Timeline, `8` Processes, `9` Diagnose, `0` Egress.

Insights is optional commentary within Diagnose, not a separate tab. The legacy `default_tab = "insights"` value aliases Diagnose.

Use `V` to cycle full/lite/dense or select `--view` at startup. Dense requires at least 130×44; lite is intended for smaller terminals. Keys can have different meanings in tabs, views and overlays; see [[Keyboard Controls]] and the [reference](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/REFERENCE.md#keyboard-controls).
