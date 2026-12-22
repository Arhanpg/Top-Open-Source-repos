# google/anonymous-tokens

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/anonymous-tokens
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:14:53+00:00

## Project purpose

The implementations follow the two IETF standards drafts:

## Why this project is used

The implementations follow the two IETF standards drafts:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Rust, Starlark
- Frameworks/libraries: Unknown / not established
- Dependency names: bssl-sys, criterion, elliptic-curve, ff, group, hash2curve, hex, hex-literal, p256, rand, sec1, serde, serde_json, sha2, subtle, zeroize
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: athm/src/backend/mod.rs, athm/src/lib.rs, athm/src/backend/boringssl.rs, athm/src/backend/cross_backend_test.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/anonymous-tokens/blob/main/README.md
- README SHA: 6309ef3251f57deecef411b2d80de22aa25d6051
- Manifests: athm/Cargo.toml
- Sampled source files: athm/src/backend/mod.rs, athm/src/lib.rs, athm/src/backend/boringssl.rs, athm/src/backend/cross_backend_test.rs
- Git tree state: captured
- Evidence fingerprint: 3d0a89929664b2cd3e5752252222cf511e3d64769b1a1770072d531a17d226b9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
