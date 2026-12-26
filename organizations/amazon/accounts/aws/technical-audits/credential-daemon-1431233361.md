# aws/credential-daemon

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/credential-daemon
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:57:23+00:00

## Project purpose

> **Pre-release preview.** credsd is provided as a pre-release preview in coordination with > Strands Box. Commands, configuration, the socket > API, and on-disk formats can change between releases, and a change does not necessarily come > with a migration path. The on-disk layout may change without a migration. Windows is for > ease of use only: there is no process-tree assessment, and serve does not run there yet.

## Why this project is used

Local daemon that keeps AWS credentials and other secrets encrypted on your machine and serves short-lived credentials to the CLI, SDKs and agents over a local socket.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell, Swift, HTML, Handlebars
- Frameworks/libraries: Unknown / not established
- Dependency names: async-trait, aws-lc-rs, aws-sdk-sso, aws-sdk-ssooidc, aws-sdk-sts, aws-smithy-types, base64, chrono, clap, credsd-client, credsd-core, der, hex, mockito, num-bigint, open, pem, percent-encoding, pkcs8, proptest, reqwest, rolesanywhere-core, rpassword, serde, serde_json, tempfile, thiserror, tokio, toml, toml_edit, tracing, tracing-subscriber, uuid, wiremock, x509-cert, zeroize
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: crates/credsd-client/src/lib.rs, crates/credsd-core/src/lib.rs, crates/credsd-core/src/providers/mod.rs, crates/credsd-core/src/providers/oauth/mod.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform support: | Platform | Install shape | Storage backend |
- Platform support: | macOS, official signed release (credsd-macos-aarch64.pkg) | User-scoped (LaunchAgent), credsd install --user | data-protection-keychain |
- Platform support: | macOS, built from source | System (LaunchDaemon), sudo credsd install | secure-enclave |
- Platform support: | Linux | System (systemd) | tpm |
- Platform support: | Windows | On the roadmap for H1 2027 | — |
- Platform support: Windows is on the roadmap for H1 2027: the storage backends exist in the code, and the service
- Platform support: transport and install shape are still being designed.
- Platform support: See Install for what each shape protects.

## Evidence and provenance

- README: https://github.com/aws/credential-daemon/blob/main/README.md
- README SHA: 21fce1200135f0b420ac3d3a57993379660aec2e
- Manifests: Cargo.toml, crates/credsd-client/Cargo.toml, crates/credsd-core/Cargo.toml, crates/credsd-daemon/Cargo.toml, crates/credsd/Cargo.toml, vendor/rolesanywhere/crates/core/Cargo.toml
- Sampled source files: crates/credsd-client/src/lib.rs, crates/credsd-core/src/lib.rs, crates/credsd-core/src/providers/mod.rs, crates/credsd-core/src/providers/oauth/mod.rs
- Git tree state: captured
- Evidence fingerprint: cf29c645c9acbefa688e319f428f2ed091b09827b57353024232cba27663d6bc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
