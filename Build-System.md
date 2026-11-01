# Build system

> Release baseline: [v0.39.0](https://github.com/matthart1983/netwatch/releases/tag/v0.39.0). Reviewed 2026-11-01. [Page source](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/wiki/Build-System.md). Development-only behavior is labeled unreleased.

Use [CONTRIBUTING](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/CONTRIBUTING.md) for build commands and [PACKAGING](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PACKAGING.md) for release channels. Build as your normal user; configure runtime capture access separately.

[Cargo.toml](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/Cargo.toml) owns the Rust minimum version and features, [Cargo.lock](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/Cargo.lock) pins dependencies, and [build.rs](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/build.rs) owns native build setup. Linux needs libpcap development files. Windows builds need the Npcap SDK; runtime capture separately needs Npcap installed. Windows-host SDK discovery/download and target-specific linker/manifest behavior are distinct.

See [[Dependencies]], [[Permissions]] and [[Testing]].

## Getting started

```bash
git clone https://github.com/matthart1983/netwatch
cd netwatch

# Build as your normal user; do not run Cargo as root.
cargo build --release
./target/release/netwatch doctor
./target/release/netwatch

# Run tests and checks before every PR
cargo test
cargo fmt --check
cargo clippy --all-targets
```

Use the minimum Rust version declared in `Cargo.toml` or newer.

**Linux:** install your distribution's libpcap development package (for example,
`libpcap-dev` on Debian/Ubuntu) before building. Live capture requires separate
[permission setup](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/REFERENCE.md#permissions); ordinary builds do not.

**Windows:** download the [Npcap SDK](https://npcap.com) and set `LIB` to the SDK's `Lib\x64` directory.

---

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/CONTRIBUTING.md#getting-started)._


## The channels

| Channel | Built by | Updated by | Source |
|---|---|---|---|
| homebrew-core (`brew install netwatch`) | Homebrew | Homebrew autobump, within hours of a tag | the tag's source archive |
| crates.io (`netwatch-tui`) | `publish` job in `release.yml` | every tag | this repository |
| `cargo binstall netwatch-tui` | nothing — reads `[package.metadata.binstall]` | every tag | the release tarballs |
| GitHub release binaries | `build` job | every tag | musl-static (Linux, also under the older `-static` names that aqua and mise ask for), native (macOS/Windows) |
| GitHub release FreeBSD binary | `build-freebsd` job, FreeBSD 13.5 VM | every tag, best-effort | dynamic against base libc/libpcap; runs on 13+ |
| GitHub release `.deb` / `.rpm` | `build` job, `cargo-deb` + `cargo-generate-rpm` | every tag | the same static binary |
| Fedora COPR | COPR builders from `packaging/rpm/netwatch.spec` | the `copr` job on each tag | built from source against system libpcap |
| apt repo on GitHub Pages | the `apt` job, from the release `.deb` files | every tag | the same static binary |
| Scoop (Windows) | ScoopInstaller/Main | the bucket's autoupdate bot | GitHub release |
| AUR `netwatch-tui`, `netwatch-tui-bin` | community maintainers | community | — |
| nixpkgs | community maintainer | community | — |
| conda-forge (`conda install -c conda-forge netwatch`) | community maintainer | community | the tag's source archive |
| `matthart1983/homebrew-tap` | — | **deprecated**, no longer updated | superseded by homebrew-core |

Only the first five are ours. The others are maintained by other people; if
they lag, the fix is a polite issue, not a commit here.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PACKAGING.md#the-channels)._


## Per-release checklist

Most of it is automatic. By hand:

1. Write the release notes under `## [Unreleased]` in `CHANGELOG.md`, and
   commit them.
2. Get a green run of each of these on that commit, the release candidate, with
   `gh workflow run <workflow> --ref <branch>`: `sandbox-lab.yml`,
   `flood-soak.yml` (a full hour, with the default inputs) and `geoip-live.yml`.
   The release guard does not wait on them, because a flaky namespace or a
   provider outage should not hold a tag, so this step is the only thing that
   does. Refresh `docs/PERFORMANCE.md` from the soak's summary.
3. On `main`, or on a `release/X.Y.Z` branch for a hotfix, run
   `scripts/release.sh X.Y.Z "summary"`. It bumps the version in `Cargo.toml`,
   `Cargo.lock` and `packaging/rpm/netwatch.spec`, and adds the spec's
   `%changelog` entry. It turns `[Unreleased]` into the version's section,
   runs `cargo test`, then commits and tags `vX.Y.Z`. It pushes nothing.
4. Run the push commands it prints.
5. For a hotfix, merge `release/X.Y.Z` back into `main`. Until it is, CI on
   `main` fails its `tags-on-main` job, and the release guard refuses the
   next tag cut from `main`.

The release workflow's first job runs `scripts/release-guard.sh`, which
refuses a tag that is not Cargo.toml's version or has no CHANGELOG section.
It then waits for `ci.yml` to pass on the tagged commit, and the workflow
builds nothing unless it does. CI runs by itself only on the head of a push to
`main` and on pull requests into it. For a tag anywhere else, such as on a
release branch or on a commit pushed together with a later one, ask for CI on
the tag with `gh workflow run ci.yml --ref vX.Y.Z`. For a release branch,
`release.sh` prints that command. If CI failed, fix it and release the fix. If the failure
was flaky, re-run the failed run with the `gh run rerun <id> --failed` the
guard prints, and then the release workflow.

Once the guard passes, the workflow builds every target, produces the
packages, generates `SHA256SUMS`, attests provenance, publishes to crates.io,
and attaches everything to the GitHub release. Homebrew and Scoop follow on
their own. COPR builds when its webhook fires.

_Shared with the [maintained reference](https://github.com/matthart1983/netwatch/blob/ef3238071042c2d9fc32178adf68c9fb8749fe2b/docs/PACKAGING.md#per-release-checklist)._
