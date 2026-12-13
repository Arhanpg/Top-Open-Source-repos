# awslabs/amazon-qldb-shell

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-qldb-shell
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T08:58:58+00:00

## Project purpose

This tool provides an interface to send PartiQL statements to Amazon Quantum Ledger Database (QLDB). This tool is not intended to be incorporated into an application or adopted for production purposes. The objective of the tool is to give developers, devops, database administrators, and anyone else interested the opportunity for rapid experimentation with QLDB and PartiQL.

## Why this project is used

This tool provides an interface to send PartiQL statements to Amazon Quantum Ledger Database (QLDB). This tool is not intended to be incorporated into an application or adopted for production purposes. The objective of the tool is to give developers, devops, database administrators, and anyone else interested the opportunity for rapid experimentation with QLDB and PartiQL.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: amazon-qldb-driver, anyhow, async-trait, atty, aws-config, aws-http, aws-sdk-qldbsession, aws-smithy-client, aws-smithy-http, aws-smithy-http-tower, aws-types, chrono, comfy-table, dirs, futures, http, ion-c-sys, ion-rs, itertools, rustyline, rustyline-derive, serde, smallvec, structopt, tempdir, thiserror, tokio, tower, tracing, tracing-appender, tracing-bunyan-formatter, tracing-subscriber, url
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/command/mod.rs, src/lib.rs, src/main.rs, src/results/mod.rs

## Setup and usage

- Installation: In general, see [releases][releases] for the latest and greatest. We provide
- Installation: prebuilt binaries for Linux, Windows and macOS. Find your platform, download,
- Installation: If your platform is not supported, feel free to open an issue!
- Installation: [releases]: https://github.com/awslabs/amazon-qldb-shell/releases

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-qldb-shell/blob/main/README.md
- README SHA: 7e06ba6db29d5578d17adb76617e5c3028fcb892
- Manifests: Cargo.toml
- Sampled source files: src/command/mod.rs, src/lib.rs, src/main.rs, src/results/mod.rs
- Git tree state: captured
- Evidence fingerprint: d5f3c61919de9efd43afce90db79dee272ae50cb6a8fb7e4535e44c890b82d44

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
