# aws/aws-codedeploy-agent

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-codedeploy-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:57:23+00:00

## Project purpose

The AWS CodeDeploy agent is a software package that, when installed and configured on an instance, makes it possible for that instance to be used in AWS CodeDeploy deployments. The agent receives deployment instructions from the CodeDeploy service, downloads your application revisions, and runs the lifecycle event hooks defined in your AppSpec file to install and validate your application on EC2/On-Premises instances.

## Why this project is used

Host Agent for AWS CodeDeploy

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: assert_cmd, aws-config, aws-credential-types, aws-sdk-s3, aws-sigv4, aws-smithy-http-client, aws-smithy-types, bitflags, chrono, clap, codedeploy-commands, filetime, flate2, getrandom, globset, http, indexmap, nu-path, openssl, predicates, proptest, reqwest, serde, serde_json, serde_yaml, serial_test, strip-ansi-escapes, subtle, tar, tempfile, thiserror, time, tokio, tracing, tracing-appender, tracing-subscriber, tracing-test, walkdir, wiremock, zip
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: crates/codedeploy-commands/src/lib.rs, src/application_specification/mod.rs, src/aws_clients/mod.rs, src/command_poller/mod.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported platforms: The agent is built and tested on the following operating systems. Linux and
- Supported platforms: Windows ship as rpm/deb and msi; macOS ships as a .pkg (see
- Supported platforms: | Platform | Versions | Architectures | Service manager |
- Supported platforms: | Amazon Linux | 2, 2023 | x86_64, aarch64 | systemd |
- Supported platforms: | RHEL, Oracle Linux | 8, 9, 10 | x86_64, aarch64 | systemd |
- Supported platforms: | Rocky Linux, CentOS Stream | 9, 10 | x86_64, aarch64 | systemd |
- Supported platforms: | SLES | 15 | x86_64, aarch64 | systemd |
- Supported platforms: | Debian | 11, 12, 13 | x86_64, aarch64 | systemd |

## Evidence and provenance

- README: https://github.com/aws/aws-codedeploy-agent/blob/main/README.md
- README SHA: 74b44234786428de72aa062b0c59412aff771646
- Manifests: Cargo.toml, Makefile, crates/codedeploy-commands/Cargo.toml
- Sampled source files: crates/codedeploy-commands/src/lib.rs, src/application_specification/mod.rs, src/aws_clients/mod.rs, src/command_poller/mod.rs
- Git tree state: captured
- Evidence fingerprint: b5d2be5e2d035b58e8758896e2a53f5da83ef9966cbefadfb8c6ea4f2440c838

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
