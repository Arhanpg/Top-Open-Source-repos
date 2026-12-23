# google/bevy_skybox_cubemap

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/bevy_skybox_cubemap
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:18:59+00:00

## Project purpose

Bevy 0.11 provides native support for this and this crate has not been updated since Bevy 0.5 and will not work with any more recent version of Bevy.

## Why this project is used

Bevy 0.11 provides native support for this and this crate has not been updated since Bevy 0.5 and will not work with any more recent version of Bevy.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, GLSL
- Frameworks/libraries: Unknown / not established
- Dependency names: bevy
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/lib.rs

## Setup and usage

- Basic usage: // Install the skybox plugin:
- Basic usage: .add_plugins(DefaultPlugins)
- Basic usage: .add_plugin(SkyboxPlugin)
- Basic usage: .add_startup_system(setup.system());
- Basic usage: // Configure the skybox.
- Basic usage: mut commands: Commands,
- Basic usage: mut skyboxes: ResMut >,
- Basic usage: mut skybox_conversion: ResMut ,

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/bevy_skybox_cubemap/blob/main/README.md
- README SHA: c0ae23a36ba7623e7c4cf444206b33ccd2e8e92b
- Manifests: Cargo.toml
- Sampled source files: src/lib.rs
- Git tree state: captured
- Evidence fingerprint: 35ea0669c3413065905cfefb5094ed07ab73d30279007f7b4fd2e4d76cd27471

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
