# NVIDIA/NeMo-Relay-Plugins

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/NeMo-Relay-Plugins
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:32:08+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026, NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

This is the public GitHub repository for NVIDIA Plugins supported by NeMo Relay.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: futures, jsonschema, nemo-relay-adaptive, nemo-relay-codecs, nemo-relay-model-pricing, nemo-relay-plugin, nemo-relay-plugin-host, nemo-relay-runtime, nemo-relay-types, redis, regex, serde, serde_json, serde_json_canonicalizer, sha2, tempfile, thiserror, tokio, tokio-stream, toml, tomli-w, uuid
- Build/package tools: Cargo manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins/response-cache-plugin/src/lib.rs, plugins/response-cache-plugin/src/record_replay/mod.rs, plugins/response-cache-plugin/src/anthropic.rs, plugins/response-cache-plugin/src/config.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/NeMo-Relay-Plugins/blob/main/README.md
- README SHA: 3d61e92efecf265f7477fa32e221e38ec46b34d8
- Manifests: pyproject.toml, plugins/response-cache-plugin/Cargo.toml
- Sampled source files: plugins/response-cache-plugin/src/lib.rs, plugins/response-cache-plugin/src/record_replay/mod.rs, plugins/response-cache-plugin/src/anthropic.rs, plugins/response-cache-plugin/src/config.rs
- Git tree state: captured
- Evidence fingerprint: 736a2d7463c2f516f7b36dae672791d9a8520032e04ff22e18190ee99893f833

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
