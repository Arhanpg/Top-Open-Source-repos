# Azure/GuestProxyAgent

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/GuestProxyAgent
- Default branch: dev
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:27:07+00:00

## Project purpose

This project introduces the Guest Proxy Agent (GPA) to enhance the security of the Azure Instance Metadata Service and Azure Wireserver endpoints (available in Azure IaaS VM/VMSS at 169.254.169.254 and 168.63.129.16 respectively). Analogous metadata servers are offered from the majority of cloud providers.

## Why this project is used

This project introduces the Guest Proxy Agent (GPA) to enhance the security of the Azure Instance Metadata Service and Azure Wireserver endpoints (available in Azure IaaS VM/VMSS at 169.254.169.254 and 168.63.129.16 respectively). Analogous metadata servers are offered from the majority of cloud providers.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, PowerShell, C#, Python, Shell, C, JavaScript, Batchfile, Dockerfile, Roff, Wolfram Language
- Frameworks/libraries: Unknown / not established
- Dependency names: base64, bitflags, clap, concurrent-queue, ctor, hex, http, http-body-util, hyper, hyper-util, itertools, libc, log, once_cell, percent-encoding, proptest, proxy_agent_shared, regex, regex-automata, serde, serde-xml-rs, serde_derive, serde_json, socket2, thiserror, thread-id, time, tokio, tokio-util, tower, tower-http, uuid
- Build/package tools: Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: proxy_agent/src/main.rs, proxy_agent/src/proxy/canonical/mod.rs, proxy_agent_extension/src/main.rs, proxy_agent_setup/src/main.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Compatibility: eBPF is available in Linux kernels 5.15+ and on Windows VMs by installing eBPF-for-Windows.
- Compatibility: The design is not dependent on any modern security hardware, but it can be further enhanced by hardware like vTPM when
- Compatibility: This project supports Azure VMs running:
- Compatibility: - Windows 10 or later
- Compatibility: - Windows Server 2019 or later

## Evidence and provenance

- README: https://github.com/Azure/GuestProxyAgent/blob/dev/README.md
- README SHA: 8d42ecaa9ca793da47a42a345d095a9182340d21
- Manifests: Cargo.toml, proxy_agent/Cargo.toml, proxy_agent_extension/Cargo.toml, proxy_agent_setup/Cargo.toml, proxy_agent_shared/Cargo.toml, docker/linux/Dockerfile
- Sampled source files: proxy_agent/src/main.rs, proxy_agent/src/proxy/canonical/mod.rs, proxy_agent_extension/src/main.rs, proxy_agent_setup/src/main.rs
- Git tree state: captured
- Evidence fingerprint: dc46ecee6576df069282181aafdd94789e08576c0f7e6fa270f07efd3fa99ef5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
