# google/android-chrono-tz

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-chrono-tz
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:51:17+00:00

## Project purpose

This crates provides a chrono TimeZone implementation to correctly fetch the local timezone on Android, using the localtime_rz and mktime_z functions from Bionic.

## Why this project is used

This crates provides a chrono TimeZone implementation to correctly fetch the local timezone on Android, using the localtime_rz and mktime_z functions from Bionic.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: chrono, libc, thiserror
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs, src/inner.rs, src/local.rs, src/sys.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/android-chrono-tz/blob/main/README.md
- README SHA: f2877ae26f82068d76ef699dcbb4694bce293009
- Manifests: Cargo.toml
- Sampled source files: src/lib.rs, src/inner.rs, src/local.rs, src/sys.rs
- Git tree state: captured
- Evidence fingerprint: 4c54007410299847d110ccb998cfde1611b3331021bc6386046edfe2a723476b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
