# google/command-fds

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/command-fds
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T20:53:46+00:00

## Project purpose

A library for passing arbitrary file descriptors when spawning child processes, and safely taking ownership of passed file descriptors within such a child process.

## Why this project is used

A Rust library for passing arbitrary file descriptors when spawning child processes.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: nix, tempfile, thiserror, tokio
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs, src/inherited.rs, src/tokio.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/command-fds/blob/main/README.md
- README SHA: 7fefd73af7dfd8300cb49e505fe656220dea6714
- Manifests: Cargo.toml
- Sampled source files: src/lib.rs, src/inherited.rs, src/tokio.rs
- Git tree state: captured
- Evidence fingerprint: df93bb47e9103c8c50c46889e7510cdcb02d93d744220b34f1f467e321784893

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
