# NVIDIA/nvidia-mnccd

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvidia-mnccd
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:27:36+00:00

## Project purpose

Nvidia Multi-Node Confidential Compute Daemon (nvidia-mnccd) is an open source privileged usermode daemon that is supposed to run either on baremental or inside a confidential VM (CVM). It is responsible for key/IV management across nodes, multi-node discovery, multi-node attestation and ensuring that all the nodes are assigned to the same tenant.

## Why this project is used

A usermode daemon responsible for key/iv management across nodes and multi-node discovery.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: bindgen, clap, daemonize, futures, getrandom, hkdf, libc, libloading, local-ip-address, once_cell, openssl, prost, protox, rcgen, serde, sha2, thiserror, tokio, tokio-retry, tokio-rustls, tokio-stream, toml, tonic, tonic-prost, tonic-prost-build, tonic-tls, tracing, tracing-journald, tracing-subscriber, x509-parser
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.rs, src/crypto.rs, src/grpc_transport_psk.rs, src/grpc_transport_tls.rs

## Setup and usage

- Usage summary: /path/to/nvidia-mnccd --help

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvidia-mnccd/blob/main/README.md
- README SHA: 3e2122f6f92b415e2a2cd51592341aab73308e28
- Manifests: Cargo.toml
- Sampled source files: src/main.rs, src/crypto.rs, src/grpc_transport_psk.rs, src/grpc_transport_tls.rs
- Git tree state: captured
- Evidence fingerprint: f18b3b73556e7c10d5cfd8b2fea661589263f48d46f5f32bb0200e46702a41bf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
