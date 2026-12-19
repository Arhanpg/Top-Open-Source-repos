# NVIDIA/aerial-isac-sdk

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/aerial-isac-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T00:01:25+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0

## Why this project is used

A GPU-accelerated SDK for integrated sensing and communication (ISAC) in 5G/6G networks

## Core features

- detect the SRS signal and form a Least-Squares channel estimate,: detect the SRS signal and form a Least-Squares channel estimate,
  - Evidence: README.md#Sensing functionality
- mitigate RF effects (frequency offset and timing drift),: mitigate RF effects (frequency offset and timing drift),
  - Evidence: README.md#Sensing functionality
- remove static clutter,: remove static clutter,
  - Evidence: README.md#Sensing functionality
- apply windowing to suppress sidelobes,: apply windowing to suppress sidelobes,
  - Evidence: README.md#Sensing functionality
- compute the Range-Doppler maps (and, in isac-dapp-001, the power-delay profile).: compute the Range-Doppler maps (and, in isac-dapp-001, the power-delay profile).
  - Evidence: README.md#Sensing functionality

## Technology stack

- Languages: Python, HTML, C++, Shell, CMake, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: array-api-compat, drjit, imageio, ipykernel, ipywidgets, jupyterlab, matplotlib, mitsuba, msgpack, numpy, plotly, pytest, scipy, sionna, sionna-rt, torch, tqdm
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/aerial_isac/pipeline/cli.py, src/aerial_isac/pipeline/neural_mti/cli.py, src/aerial_isac/pipeline/__init__.py, src/aerial_isac/pipeline/association.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/aerial-isac-sdk/blob/main/README.md
- README SHA: 05d57d7328a7a595d6fb6d43cbdb4839470a493e
- Manifests: pyproject.toml, requirements.txt, dapps/isac-dapp-001/CMakeLists.txt, dapps/isac-dapp-001/Dockerfile, dapps/isac-dapp-002/CMakeLists.txt, dapps/isac-dapp-002/Dockerfile
- Sampled source files: src/aerial_isac/pipeline/cli.py, src/aerial_isac/pipeline/neural_mti/cli.py, src/aerial_isac/pipeline/__init__.py, src/aerial_isac/pipeline/association.py
- Git tree state: captured
- Evidence fingerprint: 009c698e81195f5eb5a4c24f2c1b1183387c2d31b5f99fc1129e5de114c2857c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
