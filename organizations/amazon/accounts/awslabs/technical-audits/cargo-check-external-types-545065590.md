# awslabs/cargo-check-external-types

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cargo-check-external-types
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:53:40+00:00

## Project purpose

cargo-check-external-types ==========================

## Why this project is used

Static analysis tool for Rust library authors to set and verify which types from other libraries are allowed to be exposed in their public API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, cargo_metadata, clap, owo-colors, pest, pretty_assertions, rustdoc-types, serde, serde_json, test_bin, toml, tracing, tracing-subscriber, wildmatch
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs, src/main.rs, test-workspace-mixed/binary-crate/src/main.rs, test-workspace-mixed/lib-crate/src/lib.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/cargo-check-external-types/blob/main/README.md
- README SHA: 9a2f9d89e2ac18da8f66f88ff75cd2253fb4f5f2
- Manifests: Cargo.toml, test-workspace-mixed/Cargo.toml, test-workspace/Cargo.toml, test-workspace-mixed/binary-crate/Cargo.toml, test-workspace-mixed/lib-crate/Cargo.toml, test-workspace-mixed/proc-macro-crate/Cargo.toml
- Sampled source files: src/lib.rs, src/main.rs, test-workspace-mixed/binary-crate/src/main.rs, test-workspace-mixed/lib-crate/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: f6f5fb5d5edb91b03472c89c8150b72466ce01556b582de7c19920f36a1b1f72

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
