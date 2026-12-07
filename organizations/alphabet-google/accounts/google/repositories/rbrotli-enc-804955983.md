# google/rbrotli-enc

- Company: Alphabet (Google)
- GitHub account: [https://github.com/google](https://github.com/google)
- Mapping status: verified
- Repository: [google/rbrotli-enc](https://github.com/google/rbrotli-enc)
- Default branch: main
- README: [Open upstream README](https://github.com/google/rbrotli-enc/blob/main/README.md)
- README blob SHA: e8df828dc917f761786a9b1a35c4056a1f10d582
- README bytes captured: 904
- README truncated at capture limit: False
- Repository ID: 804955983
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T22:52:11+00:00

### Short excerpt (up to 300 words)

> This repository contains a fast Rust implementation of a Brotli encoder. The code is divided in multiple crates: bounded-utils, lsb-bitwriter and hugepage-buffer contain code that

### README headings

- A fast, safe Rust brotli encoder
- Performance

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: A fast, safe Rust brotli encoder

> This repository contains a fast Rust implementation of a Brotli encoder. The code is divided in multiple crates: bounded-utils, lsb-bitwriter and hugepage-buffer contain code that

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 183,310 |
| C | 2,816 |
| Nix | 792 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- bin/Cargo.toml (capture: captured) — dependency clues: clap, color-eyre, eyre, rbrotli-enc-lib
- bounded-utils/Cargo.toml (capture: captured) — dependency clues: paste, zerocopy
- clib/Cargo.toml (capture: captured) — dependency clues: cbindgen, rbrotli-enc-lib
- hugepage-buffer/Cargo.toml (capture: captured) — dependency clues: libc, zerocopy
- lib/Cargo.toml (capture: captured) — dependency clues: bounded-utils, criterion, hugepage-buffer, lsb-bitwriter, safe-arch-macro, zerocopy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 20
- Forks at capture: 7
- Last updated: 2026-11-05T00:08:50Z
- Last pushed: 2026-12-03T01:04:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/google/rbrotli-enc)
- [README](https://github.com/google/rbrotli-enc/blob/main/README.md)
- [Issues](https://github.com/google/rbrotli-enc/issues)
- [Releases](https://github.com/google/rbrotli-enc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
