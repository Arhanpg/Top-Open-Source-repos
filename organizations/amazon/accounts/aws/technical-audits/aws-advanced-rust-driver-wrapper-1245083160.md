# aws/aws-advanced-rust-driver-wrapper

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-advanced-rust-driver-wrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:24:27+00:00

## Project purpose

The AWS Advanced Rust Driver Wrapper sits on top of an existing Rust database driver and adds AWS-specific functionality to its connections: fast failover for Aurora clusters and Aurora Global Databases, IAM, AWS Secrets Manager, and SAML (ADFS and Okta) authentication, Blue/Green Deployment support, automatic read/write splitting, KMS client-side column encryption, and connection pooling.

## Why this project is used

The Amazon Web Services Rust Driver Wrapper is complementary to and extends the functionality of an existing Rust driver to help an application take advantage of the features of clustered databases such as Amazon Aurora.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Java
- Frameworks/libraries: Unknown / not established
- Dependency names: aes-gcm, async-trait, aws-advanced-rust-wrapper-core, aws-advanced-rust-wrapper-sqlx-mysql, aws-advanced-rust-wrapper-sqlx-postgres, aws-advanced-rust-wrapper-tokio-postgres, aws-config, aws-credential-types, aws-sdk-kms, aws-sdk-rds, aws-sdk-secretsmanager, aws-sdk-sts, aws-sigv4, aws-smithy-types, dashmap, deadpool, dotenvy, encoding_rs, enumset, env_logger, hmac, jiff, log, mockall, parking_lot, paste, percent-encoding, proc-macro2, proptest, rand, regex, reqwest, rstest, rustls, rustls-pemfile, serde, serde_json, sha2, sqlparser, sqlx, syn, thiserror, tokio, tokio-postgres, tokio-postgres-rustls, tokio-util, url, uuid, webpki-roots, zeroize
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-advanced-rust-wrapper-core/src/lib.rs, aws-advanced-rust-wrapper-core/src/monitoring/blue_green/mod.rs, aws-advanced-rust-wrapper-deadpool-internal-pooling/src/lib.rs, aws-advanced-rust-wrapper-deadpool-sqlx-mysql/src/lib.rs

## Setup and usage

- Getting started: The crates are published on crates.io. Add the
- Getting started: crate for your driver:
- Getting started: aws-advanced-rust-wrapper-tokio-postgres = "1.0.0"
- Getting started: tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
- Getting started: cargo add aws-advanced-rust-wrapper-tokio-postgres
- Getting started: Create one App and open connections through it. Wrapper properties go in the connection
- Getting started: string alongside the driver's own:
- Getting started: use aws_advanced_rust_wrapper_tokio_postgres::{App, AwsGenericClient, Error, connect};

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-advanced-rust-driver-wrapper/blob/main/README.md
- README SHA: 9259f6e8583c306e65b69f1e67ee4faa44cad282
- Manifests: Cargo.toml, aws-advanced-rust-wrapper-core/Cargo.toml, aws-advanced-rust-wrapper-deadpool-internal-pooling/Cargo.toml, aws-advanced-rust-wrapper-deadpool-sqlx-mysql/Cargo.toml, aws-advanced-rust-wrapper-deadpool-sqlx-postgres/Cargo.toml, aws-advanced-rust-wrapper-deadpool-tokio-postgres/Cargo.toml
- Sampled source files: aws-advanced-rust-wrapper-core/src/lib.rs, aws-advanced-rust-wrapper-core/src/monitoring/blue_green/mod.rs, aws-advanced-rust-wrapper-deadpool-internal-pooling/src/lib.rs, aws-advanced-rust-wrapper-deadpool-sqlx-mysql/src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 5963be297f8fc599d3f25dae3edb8ce8b0353809fb990accdd6b139bae677d75

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
