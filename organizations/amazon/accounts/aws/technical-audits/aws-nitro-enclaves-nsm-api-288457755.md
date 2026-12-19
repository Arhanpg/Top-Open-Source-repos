# aws/aws-nitro-enclaves-nsm-api

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-nitro-enclaves-nsm-api
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:39:05+00:00

## Project purpose

[version]: https://img.shields.io/crates/v/aws-nitro-enclaves-nsm-api.svg [crates.io]: https://crates.io/crates/aws-nitro-enclaves-nsm-api [docs]: https://img.shields.io/docsrs/aws-nitro-enclaves-nsm-api [docs.rs]: https://docs.rs/aws-nitro-enclaves-nsm-api [msrv]: https://img.shields.io/badge/MSRV-1.63.0-blue

## Why this project is used

This provides a library for interacting with the Nitro Secure Module, which provides Nitro Enclaves with attestation capability.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, C++, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-nitro-enclaves-nsm-api, cbindgen, ciborium, hex, libc, log, nix, nsm-lib, serde, serde_bytes, signal-hook, threadpool, vsock
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nsm-lib/src/lib.rs, src/api/mod.rs, src/driver/mod.rs, src/lib.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security issue notifications: If you discover a potential security issue in the Nitro Enclaves NSM API, we ask that you notify AWS
- Security issue notifications: vulnerability reporting page.
- Security issue notifications: Please do **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/aws-nitro-enclaves-nsm-api/blob/main/README.md
- README SHA: 767d9ee4469f5d3d67c8ce8fce12b084596bb4f1
- Manifests: Cargo.toml, Makefile, nsm-lib/Cargo.toml, nsm-test/Cargo.toml, nsm-test/Makefile
- Sampled source files: nsm-lib/src/lib.rs, src/api/mod.rs, src/driver/mod.rs, src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 1dff7ecc39ec89828d3a240b0b18016552bd6ad2db3d7d2c1d19e6a8583bb527

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
