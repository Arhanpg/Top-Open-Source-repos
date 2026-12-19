# NVIDIA/cdf-augmentation

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cdf-augmentation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:17:49+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

Containerized generative-AI pipeline that transforms video, image, and text inputs into large, diverse, physically grounded datasets for model training and evaluation

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile, Standard ML
- Frameworks/libraries: Unknown / not established
- Dependency names: av, multi-storage-client, omegaconf, openai, opencv-python-headless, pydantic, pyyaml, requests
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modules/cli.py, modules/__init__.py, modules/aug_utils/__init__.py, modules/aug_utils/common.py

## Setup and usage

- Usage: The commands below assume your user can access the Docker daemon. Prefix them with sudo if not, and use sudo -E when forwarding exported environment variables.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cdf-augmentation/blob/main/README.md
- README SHA: 9d5a11ab068aad2cd85dd921b4eb22cbf0d722bb
- Manifests: pyproject.toml, docker/Dockerfile
- Sampled source files: modules/cli.py, modules/__init__.py, modules/aug_utils/__init__.py, modules/aug_utils/common.py
- Git tree state: captured
- Evidence fingerprint: e9dc929f8f5125f61f440778ec51101cbe6e27397723964c393c1ce1ea35e951

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
