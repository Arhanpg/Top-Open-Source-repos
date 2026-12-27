# sap-tutorials/tutorials-rs

- Company: SAP
- GitHub account: [https://github.com/sap-tutorials](https://github.com/sap-tutorials)
- Mapping status: official-directory-listed
- Repository: [sap-tutorials/tutorials-rs](https://github.com/sap-tutorials/tutorials-rs)
- Default branch: main
- README: [Open upstream README](https://github.com/sap-tutorials/tutorials-rs/blob/main/README.md)
- README blob SHA: e221afc841b12ea827455760d721381d7f6bc468
- README bytes captured: 8840
- README truncated at capture limit: False
- Repository ID: 1503551695
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Pure-Rust domain services and shared crates for SAP Developers Tutorials (tutorials-ims), built on sap-btp-rs

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T11:27:38+00:00

### Short excerpt (up to 300 words)

> Pure-Rust domain services and

### README headings

- tutorials-rs
- Workspace Structure
- Track 1A — Server-Side Publish & Render Engine (`tutorials-publisher-rs`)
- Track 2 — Unified Pure-Rust MCP Server (`tutorials-mcp-rs`, #3531)
- Track 3 — Pure-Rust SAGE Backend & WASM-Ready Naming/Rules Core (`tutorials-sage-rs`, #3532)
- Track 5 — Standalone Parallel CDS Syntax Highlighter (`tutorials-highlight-cds`, #3534)
- Track 1B — Shared Rust v2 Tutorial Parser, Linter & Webhook Pipeline (`tutorials-parser`, #3529)
- Track 1C — Zero-Hugo Tutorial Renderer & SEO Feed Generator (`tutorials-renderer`, #3530)
- Development
- Requires sibling checkout at ../sap-btp-rs
- Cloud Foundry Deployment
- Licensing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: tutorials-rs

> Pure-Rust domain services and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 2,211,511 |
| JavaScript | 6,575 |
| Shell | 1,884 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured)
- bins/tutorials-highlight-cds/Cargo.toml (capture: captured) — dependency clues: clap, rayon, tutorials-cds-highlight
- bins/tutorials-lint-cli/Cargo.toml (capture: captured) — dependency clues: chrono, clap, rayon, serde, serde_json, tutorials-parser
- bins/tutorials-mcp-rs/Cargo.toml (capture: captured) — dependency clues: axum, base64, clap, flate2, http-body-util, regex, reqwest, sap-btp-destination, sap-btp-env, sap-btp-observability, sap-btp-xssec, sap-hdbhelper-pool, serde, serde_json, thiserror, tokio, tower, tracing, tutorials-mcp-db, tutorials-step-slicer
- bins/tutorials-publisher-rs/Cargo.toml (capture: captured) — dependency clues: axum, base64, clap, flate2, http-body-util, reqwest, sap-btp-credstore, sap-btp-env, sap-btp-observability, sap-hdbhelper-pool, serde, serde_json, thiserror, tokio, tower, tracing, tutorials-catalog-html, tutorials-images, tutorials-parser, tutorials-publish-db
- bins/tutorials-sage-rs/Cargo.toml (capture: captured) — dependency clues: async-trait, axum, bytes, chrono, clap, http-body-util, sap-btp-credstore, sap-btp-env, sap-btp-observability, sap-btp-xssec, sap-hdbhelper-pool, serde, serde_json, tokio, tower, tracing, tutorials-naming, tutorials-parser, tutorials-renderer, tutorials-rules-vr

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-19T18:08:06Z
- Last pushed: 2026-12-23T06:57:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/sap-tutorials/tutorials-rs)
- [README](https://github.com/sap-tutorials/tutorials-rs/blob/main/README.md)
- [Issues](https://github.com/sap-tutorials/tutorials-rs/issues)
- [Releases](https://github.com/sap-tutorials/tutorials-rs/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
