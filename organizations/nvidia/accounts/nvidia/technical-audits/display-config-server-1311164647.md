# NVIDIA/display-config-server

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/display-config-server
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:50:58+00:00

## Project purpose

A leasing server that configures displays and leases them to Vulkan Direct-to-Display (D2D) applications on demand. This supports display walls and advanced workstation features on platforms which do not have X11-based features such as NVIDIA Mosaic.

## Why this project is used

Configuration and persistence server for workstation display features

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, ash, clap, dcs-client, drm, drm-fourcc, gbm, libc, png, serde, serde_yaml, smithay, tracing, tracing-subscriber, wayland-client, wayland-protocols, wayland-scanner, wayland-server
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dcs-client/src/lib.rs, dcs-test/src/main.rs, dcs-tool/src/main.rs, src/attribute/mod.rs

## Setup and usage

- Usage examples: The examples below assume display-config-server and dcs-tool are on your
- Usage examples: PATH and that you are running as a user with access to /dev/dri.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/display-config-server/blob/main/README.md
- README SHA: 644dae4b05b661f4bef3fbffd4aca28373250c95
- Manifests: Cargo.toml, dcs-client/Cargo.toml, dcs-test/Cargo.toml, dcs-tool/Cargo.toml
- Sampled source files: dcs-client/src/lib.rs, dcs-test/src/main.rs, dcs-tool/src/main.rs, src/attribute/mod.rs
- Git tree state: captured
- Evidence fingerprint: 0501a6f61599743385dfb97aa2d4547ff0d1c44876512c6cc4bc3901383f7c8d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
