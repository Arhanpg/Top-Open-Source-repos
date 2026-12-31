# aws/ec2-instance-connect-config-rust

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/ec2-instance-connect-config-rust
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:04:10+00:00

## Project purpose

This package contains the on-instance agent that enables Amazon EC2 Instance Connect.

## Why this project is used

EC2 Instance Connect on-instance agent: the sshd AuthorizedKeysCommand that fetches and verifies temporary SSH public keys from the instance metadata service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell, Dockerfile, Handlebars, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: base64, const-oid, ec2-instance-connect, libfuzzer-sys, p256, p384, proptest, regex-lite, rsa, rustls-native-certs, rustls-pki-types, rustls-webpki, sha1, sha2, ssh-key, subtle, tempfile, thiserror, ureq, x509-cert, x509-ocsp, zeroize
- Build/package tools: Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs, src/main.rs, src/certificate.rs, src/constants.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported platforms: | Operating system | Releases | Architectures | Package |
- Supported platforms: | Amazon Linux | 2023, 2027 | x86_64, aarch64 | RPM |
- Supported platforms: | Red Hat Enterprise Linux | 8, 9, 10 | x86_64, aarch64 | RPM |
- Supported platforms: | CentOS Stream | 9, 10 | x86_64, aarch64 | RPM |
- Supported platforms: | Ubuntu | 22.04, 24.04, 26.04 | amd64, arm64 | DEB |
- Supported platforms: | macOS, on the EC2 macOS AMIs | 15 | arm64, x86_64 | PKG, universal binary |
- Supported platforms: | macOS, on the EC2 macOS AMIs | 26, 27 | arm64 | PKG, universal binary |
- Supported platforms: Other platforms, Windows included, are not supported.

## Evidence and provenance

- README: https://github.com/aws/ec2-instance-connect-config-rust/blob/main/README.md
- README SHA: 8f7e13544f3ff99348a015b86565ea83ca0a62b7
- Manifests: Cargo.toml, fuzz/Cargo.toml, selinux/Makefile, docker/amazonlinux/Dockerfile, docker/rhel/Dockerfile, docker/selinux/Dockerfile
- Sampled source files: src/lib.rs, src/main.rs, src/certificate.rs, src/constants.rs
- Git tree state: captured
- Evidence fingerprint: c627ce183bf0d38d44a4e2a6706c7d85f07513f20c7661e69a443af498df51ed

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
