# google/authenticode-rs

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/authenticode-rs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:25:49+00:00

## Project purpose

This repo contains tools for working with authenticode signatures as defined in the [PE format]. There are two Rust packages:

## Why this project is used

Rust tools for working with Authenticode

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, authenticode, base16ct, clap, cms, const-oid, der, digest, fs-err, object, sha1, sha2, spki, tempfile, x509-cert
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: authenticode-tool/src/main.rs, authenticode/src/lib.rs, xtask/src/main.rs, authenticode/src/authenticode_digest.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/authenticode-rs/blob/main/README.md
- README SHA: c892ad8d5dfab5cc6e901ae86bb46310e09028fc
- Manifests: Cargo.toml, authenticode-tool/Cargo.toml, authenticode/Cargo.toml, xtask/Cargo.toml
- Sampled source files: authenticode-tool/src/main.rs, authenticode/src/lib.rs, xtask/src/main.rs, authenticode/src/authenticode_digest.rs
- Git tree state: captured
- Evidence fingerprint: 3cce36d9dc4fb7ab69d590630ea96cfd20a6d22e2290adaf34563f3a91cc6778

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
