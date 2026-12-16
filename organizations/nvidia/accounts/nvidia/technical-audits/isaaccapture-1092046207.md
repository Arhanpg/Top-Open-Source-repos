# NVIDIA/IsaacCapture

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/IsaacCapture
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T08:03:59+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2025-2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

Shared capture infrastructure for teleoperation and egocentric data.

## Core features

- Unified stack for sim & real teleoperation: Unified stack for sim & real teleoperation
  - Evidence: README.md#Key Features
- Standardized device interface: Standardized device interface
  - Evidence: README.md#Key Features
- Flexible retargeting framework: Flexible retargeting framework
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, C++, CMake, Shell, JavaScript, GLSL, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: jsonschema, myst-parser, numpy, nvidia-sphinx-theme, pyyaml, sphinx, sphinx-copybutton, sphinx-design, sphinx-multiversion, zarr
- Build/package tools: CMake configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deps/cloudxr/webxr_client/gooeyxr/src/icon/index.ts, deps/cloudxr/webxr_client/gooeyxr/src/index.ts, deps/cloudxr/webxr_client/gooeyxr/src/layout/index.ts, deps/cloudxr/webxr_client/gooeyxr/src/render/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/IsaacCapture/blob/main/README.md
- README SHA: af7f3dd8f46c1e7f02ed63e3e3e382ab41e4c5ae
- Manifests: CMakeLists.txt, pyproject.toml, data_quality_toolkit/pyproject.toml, deps/CMakeLists.txt, docs/Makefile, docs/requirements.txt
- Sampled source files: deps/cloudxr/webxr_client/gooeyxr/src/icon/index.ts, deps/cloudxr/webxr_client/gooeyxr/src/index.ts, deps/cloudxr/webxr_client/gooeyxr/src/layout/index.ts, deps/cloudxr/webxr_client/gooeyxr/src/render/index.ts
- Git tree state: captured
- Evidence fingerprint: 1f1dcda14aa835b469df6f1165d598f434fe15f6e2be3b0f5ad84d072829a50b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
