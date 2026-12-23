# aws/aws-nitro-enclaves-cli

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-nitro-enclaves-cli
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:21:08+00:00

## Project purpose

[msrv]: https://img.shields.io/badge/MSRV-1.94.1-blue

## Why this project is used

Tooling for Nitro Enclave Management

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, C, Shell, Python, Makefile, Dockerfile, Handlebars
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-nitro-enclaves-image-format, base64, bollard, chrono, ciborium, clap, driver-bindings, eif_loader, enclave_build, flate2, flexi_logger, futures, hex, inotify, lazy_static, libc, log, nix, openssl, page_size, serde, serde_json, sha2, signal-hook, tar, tempfile, tokio, url, vmm-sys-util, vsock
- Build/package tools: Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: driver-bindings/src/lib.rs, eif_loader/src/lib.rs, enclave_build/src/lib.rs, enclave_build/src/main.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security issue notifications: If you discover a potential security issue in nitro-cli, we ask that you notify AWS
- Security issue notifications: vulnerability reporting page.
- Security issue notifications: Please do **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/aws-nitro-enclaves-cli/blob/main/README.md
- README SHA: 2ad74a72e1f96efd62bdb11e7612e3c337060f81
- Manifests: Cargo.toml, Makefile, driver-bindings/Cargo.toml, eif_loader/Cargo.toml, enclave_build/Cargo.toml, tools/Dockerfile
- Sampled source files: driver-bindings/src/lib.rs, eif_loader/src/lib.rs, enclave_build/src/lib.rs, enclave_build/src/main.rs
- Git tree state: captured
- Evidence fingerprint: 22f0d3a0e259ccbe6dd7b24907442e1dee371984da7088637286b39c336b1197

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
