# Azure/aci-edge-sandbox

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/aci-edge-sandbox
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:20:58+00:00

## Project purpose

ACI Edge Sandbox enables containerized applications to run in lightweight, Hyper-V isolated environments on edge devices and on-premises infrastructure, without requiring the Azure control plane, giving you guarantees that your application is as isolated in a container as it would be in a VM.

## Why this project is used

ACI SDK for Creating Hyper-V isolated Sandboxes on Edge devices.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: aci_edge_sandboxes_model, getrandom, humantime, libloading, nvx, serde, serde_json, sha2, static_assertions, tempfile, thiserror, tokio
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aci-edge-sandbox/model/src/lib.rs, aci-edge-sandbox/src/agent/mod.rs, aci-edge-sandbox/src/lib.rs, aci-edge-sandbox/model/src/capabilities.rs

## Setup and usage

- Getting started: The SDK is the aci_edge_sandboxes Rust crate in aci-edge-sandbox/. Its
- Getting started: README describes the API, backends, and configuration.
- Getting started: Building it needs Rust 1.89 or later and Git:
- Getting started: ACI_EDGE_SANDBOXES_AGENT_BUNDLE=skip cargo test --all-features
- Getting started: The skip variable keeps --all-features builds from downloading the edge agent bundle.

## Limitations and caveats

- Security: **Please do not report security vulnerabilities through public GitHub issues.**
- Security: For instructions on reporting security issues, see SECURITY.md.

## Evidence and provenance

- README: https://github.com/Azure/aci-edge-sandbox/blob/main/README.md
- README SHA: c25b0bfe17687470cf398442ce28a3d0af3dd177
- Manifests: aci-edge-sandbox/Cargo.toml, aci-edge-sandbox/model/Cargo.toml
- Sampled source files: aci-edge-sandbox/model/src/lib.rs, aci-edge-sandbox/src/agent/mod.rs, aci-edge-sandbox/src/lib.rs, aci-edge-sandbox/model/src/capabilities.rs
- Git tree state: captured
- Evidence fingerprint: dc8bddb1df7de5e629cce124d22b884f59a764038c0ffc3a7fba9d400302bad7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
