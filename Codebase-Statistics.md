# Codebase measurements

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/7e79eb92b9f85e3eafa3138df3d32620a0a419c3/docs/wiki/Codebase-Statistics.md). Development-only behavior is labeled unreleased.

The old v0.24.0 counts are retired. Counts vary by revision, generated code and test discovery method and do not establish quality or supported behavior.

For a checkout, `git ls-files '*.rs'` lists tracked Rust files. Use Cargo's test discovery for the relevant package, features and target rather than counting `#[test]` strings.

See [[Testing]], [[Module Reference]] and [[Platform Support]] for maintained guidance.
