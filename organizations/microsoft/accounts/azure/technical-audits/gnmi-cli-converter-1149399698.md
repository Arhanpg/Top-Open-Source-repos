# Azure/GNMI-CLI-Converter

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/GNMI-CLI-Converter
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:13:30+00:00

## Project purpose

A library that converts gNMI JSON telemetry responses into the human-readable tabular output used by SONiC network switch CLI show commands.

## Why this project is used

This lib convert GNMI JSON output convert to CLI format

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: clap, comfy-table, criterion, lazy_static, natsort, once_cell, pretty_assertions, pytest, pytest-cov, regex, serde, serde_json, tabulate, tempfile, thiserror
- Build/package tools: Cargo manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: rust/gnmi_cli_lib/src/common/mod.rs, rust/gnmi_cli_lib/src/formatters/mod.rs, rust/gnmi_cli_lib/src/lib.rs, rust/gnmi_cli_lib/src/main.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See SECURITY.md for Microsoft's security reporting policy.

## Evidence and provenance

- README: https://github.com/Azure/GNMI-CLI-Converter/blob/master/README.md
- README SHA: 901d2dfdeb3618c143345b8907015ea95c242eb7
- Manifests: python/gnmi_cli_lib/pyproject.toml, python/gnmi_cli_lib/requirements.txt, rust/gnmi_cli_lib/Cargo.toml
- Sampled source files: rust/gnmi_cli_lib/src/common/mod.rs, rust/gnmi_cli_lib/src/formatters/mod.rs, rust/gnmi_cli_lib/src/lib.rs, rust/gnmi_cli_lib/src/main.rs
- Git tree state: captured
- Evidence fingerprint: 523ba43f554c9e6b5105f19a31429ac4b353ac00096ee8268199555843d1e1bd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
