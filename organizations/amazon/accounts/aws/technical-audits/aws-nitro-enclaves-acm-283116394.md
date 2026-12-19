# aws/aws-nitro-enclaves-acm

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-nitro-enclaves-acm
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:31:45+00:00

## Project purpose

This is a PKCS#11 provider intended to be executed within the confines of a Nitro Enclave.

## Why this project is used

AWS Certificate Manager for Nitro Enclaves allows the use of public and private SSL/TLS certificates with web applications and web servers running on Amazon EC2 instances with AWS Nitro Enclaves.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell, TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, aws-cdk-lib, commander, constructs, dotenv, jest, lazy_static, log, nix, serde, serde_json, serde_yaml, ts-jest, ts-node, typescript, vtok_common, vtok_rpc
- Build/package tools: Cargo manifest, Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/vtok_agent/src/agent/mod.rs, src/vtok_agent/src/main.rs, src/vtok_common/src/lib.rs, src/vtok_common/src/util/mod.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security issue notifications: If you discover a potential security issue in ACM for Nitro Enclaves, we ask that you notify AWS
- Security issue notifications: vulnerability reporting page.
- Security issue notifications: Please do **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/aws-nitro-enclaves-acm/blob/main/README.md
- README SHA: 6ec292d64257ad5d61334824163801fda07726f0
- Manifests: Cargo.toml, cdk/package.json, env/eif/Dockerfile, env/enclave/Dockerfile, env/parent/Dockerfile, src/vtok_agent/Cargo.toml
- Sampled source files: src/vtok_agent/src/agent/mod.rs, src/vtok_agent/src/main.rs, src/vtok_common/src/lib.rs, src/vtok_common/src/util/mod.rs
- Git tree state: captured
- Evidence fingerprint: fbc6b4a69991ba591382b26bb539fc9a75bd1d02f969146aa95252fa82216c82

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
