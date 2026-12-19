# awslabs/avp-local-agent

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/avp-local-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:00:45+00:00

## Project purpose

This crate is experimental.

## Why this project is used

This crate is experimental.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: async-trait, avp-local-agent, aws-config, aws-credential-types, aws-sdk-verifiedpermissions, aws-smithy-async, aws-smithy-runtime, aws-smithy-runtime-api, aws-smithy-types, aws-types, backon, cedar-local-agent, cedar-policy, chrono, derive_builder, nom, serde, serde_json, thiserror, tokio, tracing
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs, src/private/mod.rs, src/private/sources/cache/mod.rs, src/private/sources/mod.rs

## Setup and usage

- Usage: Amazon Verified Permissions agent can be used in your application by depending
- Usage: on the avp-local-agent crate.
- Usage: Add avp-local-agent as a dependency in your Cargo.toml file. For example:
- Usage: avp-local-agent = "2"
- Usage: Note: AWS dependencies required for specifying the region and optionally building
- Usage: a credentials' provider. See Managing AWS Credentials below for more details on how to configure AWS credentials.
- Quick Start: Build an authorizer that uses an existing Amazon Verified Permissions
- Quick Start: Build an Amazon Verified Permissions client:

## Limitations and caveats

- General Security Notes: The following is a high level description of some security concerns to keep in mind when using the avp-local-agent
- General Security Notes: to enable local evaluation of Cedar policies stored in Amazon Verified Permissions Policy Stores.

## Evidence and provenance

- README: https://github.com/awslabs/avp-local-agent/blob/main/README.md
- README SHA: caaa134f505d4cd21425c954914e7af85af4c5e2
- Manifests: Cargo.toml, examples/simple_semver_check/Cargo.toml
- Sampled source files: src/lib.rs, src/private/mod.rs, src/private/sources/cache/mod.rs, src/private/sources/mod.rs
- Git tree state: captured
- Evidence fingerprint: 62108c4915dc86cf6ca2a8165bcc5fa5d9de9cdb9beefe0e6d0c79e66a46bf40

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
