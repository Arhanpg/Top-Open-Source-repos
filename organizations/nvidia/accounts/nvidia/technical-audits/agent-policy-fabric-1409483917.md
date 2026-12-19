# NVIDIA/agent-policy-fabric

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/agent-policy-fabric
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:11:25+00:00

## Project purpose

> **Project status:** APF is developed primarily by NVIDIA and follows internal roadmaps and development priorities. Community contributions are welcome and reviewed, but acceptance depends on how well they fit with project goals. See CONTRIBUTING.md before opening a pull request.

## Why this project is used

APF is the enterprise policy layer for agentic workloads: one signed policy, enforced at admission and on every request.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Shell, Python, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, apf-bundle, apf-compiler, apf-policy-eval, apf-proto, apf-types, base64, chrono, clap, ed25519-dalek, getrandom, hex, jsonschema, nix, p256, prost, prost-types, rand, semver, serde, serde_json, serde_yaml, sha2, tempfile, thiserror, time, toml, tracing, tracing-subscriber, uuid, yaml-sigil-core, yaml-sigil-signing, yaml-sigil-traits, yaml-sigil-verification
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: crates/apf-audit/src/lib.rs, crates/apf-bundle/src/lib.rs, crates/apf-bundle/src/signing/mod.rs, crates/apf-compile/src/main.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/agent-policy-fabric/blob/main/README.md
- README SHA: 24e89fbee328ca3cd576461e56d2262a4700a122
- Manifests: Cargo.toml, xtask/Cargo.toml, crates/apf-audit/Cargo.toml, crates/apf-bundle/Cargo.toml, crates/apf-compile/Cargo.toml, crates/apf-compiler/Cargo.toml
- Sampled source files: crates/apf-audit/src/lib.rs, crates/apf-bundle/src/lib.rs, crates/apf-bundle/src/signing/mod.rs, crates/apf-compile/src/main.rs
- Git tree state: captured
- Evidence fingerprint: dfb4196ef4eaa52137e9dc7d046c9af8cdd76caba14dee8ef2cd74bbedea2d6f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
