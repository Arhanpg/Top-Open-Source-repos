# aws/chrony-candm

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/chrony-candm
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:27:40+00:00

## Project purpose

chrony-candm is a Rust crate for communicating with Chrony's control & monitoring interface. It provides programmatic access to information about Chrony's status that one would otherwise have to scrape from the output of chronyc. For API documentation, see docs.rs.

## Why this project is used

Rust API for Chrony's control & monitoring interface

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: arrayvec, bitflags, bytes, chrono, chrony-candm-derive, clap, futures, hex, libc, num_enum, proc-macro2, quote, rand, siphasher, syn, thiserror, tokio
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: chrony-candm-derive/src/lib.rs, chrony-candm/src/lib.rs, chrony-candm/src/async_net.rs, chrony-candm/src/common.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/chrony-candm/blob/main/README.md
- README SHA: dd3ba8d966b59e20137e56933c915712ae09ca1b
- Manifests: Cargo.toml, chrony-candm-derive/Cargo.toml, chrony-candm/Cargo.toml
- Sampled source files: chrony-candm-derive/src/lib.rs, chrony-candm/src/lib.rs, chrony-candm/src/async_net.rs, chrony-candm/src/common.rs
- Git tree state: captured
- Evidence fingerprint: c7ec24157917f356b3c7f37baad6f418c1416971a97db29580bda1fcc4f60f0d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
