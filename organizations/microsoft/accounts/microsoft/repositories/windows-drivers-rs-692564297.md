# microsoft/windows-drivers-rs

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/windows-drivers-rs](https://github.com/microsoft/windows-drivers-rs)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/windows-drivers-rs/blob/main/README.md)
- README blob SHA: 2365652f0ff007cdcd75353c3957b1fe2d7c7e06
- README bytes captured: 11586
- README truncated at capture limit: False
- Repository ID: 692564297
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Platform that enables Windows driver development in Rust

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:59:14+00:00

### Short excerpt (up to 300 words)

> For a specific target: Binding generation via bindgen

### README headings

- windows-drivers-rs
- <a name="supported-configs">Supported Configurations
- Repo Layout
- Getting Started
- Build Requirements
- Adding windows-drivers-rs to Your Driver Package
- Cargo Make
- Argument Forwarding
- Examples
- Driver Package Signature Verification
- Contact
- Crates.io Release Policy
- Trademark Notice

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Examples

> For a specific target:

### Technology and requirements: Build Requirements

> Binding generation via bindgen

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 1,202,776 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- crates/cargo-wdk/Cargo.toml (capture: captured) — dependency clues: anyhow, assert_cmd, assert_fs, cargo_metadata, clap, clap-cargo, clap-verbosity-flag, include_dir, mockall, mockall_double, predicates, regex, serde_json, sha2, thiserror, tracing, tracing-subscriber, wdk-build, windows
- crates/wdk-alloc/Cargo.toml (capture: captured) — dependency clues: tracing, tracing-subscriber, wdk-build, wdk-sys
- crates/wdk-build/Cargo.toml (capture: captured) — dependency clues: anyhow, assert_fs, bindgen, camino, cargo_metadata, cfg-if, clap, clap-cargo, paste, regex, rustversion, semver, serde, serde_json, thiserror, tracing, windows
- crates/wdk-macros/Cargo.toml (capture: captured) — dependency clues: cfg-if, fs4, itertools, pretty_assertions, proc-macro2, quote, scratch, serde, serde_json, syn
- crates/wdk-panic/Cargo.toml (capture: captured) — dependency clues: tracing, tracing-subscriber, wdk, wdk-build

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 1949
- Forks at capture: 143
- Last updated: 2026-12-05T14:40:36Z
- Last pushed: 2026-12-03T23:42:13Z
- Topics: drivers, rust, rust-lang, rust-library, wdf, wdk, windows

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/windows-drivers-rs)
- [README](https://github.com/microsoft/windows-drivers-rs/blob/main/README.md)
- [Issues](https://github.com/microsoft/windows-drivers-rs/issues)
- [Releases](https://github.com/microsoft/windows-drivers-rs/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
