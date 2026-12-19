# Tencent/tencent-goosefs-rust-sdk

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/tencent-goosefs-rust-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:36:45+00:00

## Project purpose

A native Rust client library that communicates directly with Goosefs Master/Worker via gRPC (tonic/protobuf).

## Why this project is used

Tencent Cloud GooseFS RUST SDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Python, Shell, TypeScript, CSS, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @docusaurus/core, @docusaurus/module-type-aliases, @docusaurus/plugin-pwa, @docusaurus/preset-classic, @docusaurus/tsconfig, @docusaurus/types, @mdx-js/react, arc-swap, async-trait, bytes, clsx, criterion, dashmap, fastrand, foyer-common, foyer-memory, futures, goosefs-sdk, hostname, itoa, lru, prism-react-renderer, prost, pyo3, pyo3-async-runtimes, rand, react, react-dom, reqwest, serde, thiserror, tokio, tokio-stream, tonic, tonic-prost, tonic-prost-build, tracing, tracing-subscriber, typescript, uuid, xxhash-rust
- Build/package tools: Cargo manifest, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bindings/python/src/lib.rs, src/auth/mod.rs, src/block/mod.rs, src/cache/mod.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- goosefs.security.authentication.type=NOSASL: > **Important:** After changing the authentication type, you must restart the Goosefs cluster for the change to take effect.
- goosefs.security.authentication.type=NOSASL: **Client-Side Configuration**
- goosefs.security.authentication.type=NOSASL: use goosefs_sdk::auth::AuthType;
- goosefs.security.authentication.type=NOSASL: use goosefs_sdk::config::GoosefsConfig;
- goosefs.security.authentication.type=NOSASL: use std::time::Duration;
- goosefs.security.authentication.type=NOSASL: // ── SIMPLE mode (default) ──
- goosefs.security.authentication.type=NOSASL: // GoosefsConfig::new() defaults to SIMPLE + current OS username.
- goosefs.security.authentication.type=NOSASL: // No extra configuration needed in most cases.

## Evidence and provenance

- README: https://github.com/Tencent/tencent-goosefs-rust-sdk/blob/main/README.md
- README SHA: 62f001788b660b085928cc8c52d7a90266a6dedc
- Manifests: Cargo.toml, website/package.json, bindings/python/Cargo.toml, bindings/python/pyproject.toml
- Sampled source files: bindings/python/src/lib.rs, src/auth/mod.rs, src/block/mod.rs, src/cache/mod.rs
- Git tree state: captured
- Evidence fingerprint: 2bde961e2a2738ee1861f8d7935ad2b34815c4002090dab916ed9ca3474417b3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
