# microsoft/preflate-rs

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/preflate-rs](https://github.com/microsoft/preflate-rs)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/preflate-rs/blob/main/README.md)
- README blob SHA: 4134ed63105a19fda1233372c84be7cf2c04febb
- README bytes captured: 7105
- README truncated at capture limit: False
- Repository ID: 701710371
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Library to losslessly re-compress DEFLATE data (zlib, zip, docx, pdf, png, etc) 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:45:17+00:00

### Short excerpt (up to 300 words)

> For direct use of **No unsafe code** — Rust 1.99.1 or above

### README headings

- preflate-rs
- Why preflate-rs?
- How It Works
- Analysis (compress direction)
- Reconstruction (decompress direction)
- Supported Compressors
- Reconstruction Overhead
- Workspace Layout
- Getting Started
- Requirements
- Build from Source
- Using the CLI
- Library Usage
- Design Notes
- Contributing
- Code of Conduct
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Library Usage

> For direct use of

### Architecture and design: Design Notes

> **No unsafe code** —

### Technology and requirements: Requirements

> Rust 1.99.1 or above

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 650,104 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: libdeflate-sys, libz-ng-sys, libz-sys, miniz_oxide, preflate-container, preflate-rs
- container/Cargo.toml (capture: captured) — dependency clues: adler32, byteorder, crc32fast, env_logger, lepton_jpeg, log, miniz_oxide, preflate-rs, webp, zstd
- dll/Cargo.toml (capture: captured) — dependency clues: preflate-container, preflate-rs
- fuzz/Cargo.toml (capture: captured) — dependency clues: libfuzzer-sys, preflate-container, preflate-rs
- preflate/Cargo.toml (capture: captured) — dependency clues: bitcode, byteorder, crc32fast, default-boxed, deranged, env_logger
- util/Cargo.toml (capture: captured) — dependency clues: clap, cpu-time, crc32fast, env_logger, log, miniz_oxide, preflate-container, preflate-rs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 40
- Forks at capture: 16
- Last updated: 2026-11-24T04:38:08Z
- Last pushed: 2026-11-27T16:29:58Z
- Topics: compression, deflate, deflate-algorithm, deflate-compression

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/preflate-rs)
- [README](https://github.com/microsoft/preflate-rs/blob/main/README.md)
- [Issues](https://github.com/microsoft/preflate-rs/issues)
- [Releases](https://github.com/microsoft/preflate-rs/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
