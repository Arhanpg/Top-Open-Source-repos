# NVIDIA/TransformerEngine

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/TransformerEngine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:59:25+00:00

## Project purpose

.. Copyright (c) 2022-2026, NVIDIA CORPORATION & AFFILIATES. All rights reserved.

## Why this project is used

A library for accelerating Transformer models on NVIDIA GPUs, including using 8-bit and 4-bit floating point (FP8 and FP4) precision on Hopper, Ada and Blackwell GPUs, to provide better performance with lower memory utilization in both training and inference.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Cuda, C++, C, Shell, CMake, Standard ML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: transformer_engine/common/cast/core/grouped_tma_workspace.h, .github/actions/build-pytorch-wheel/build.sh, .github/scripts/check_for_ngc_images.sh, benchmarks/attention/benchmark_attention.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/TransformerEngine/blob/main/README.rst
- README SHA: 28b82d60b8d218b9efe52436c190eada9d028368
- Manifests: pyproject.toml, setup.py, docs/Makefile, tests/cpp/CMakeLists.txt, tests/cpp_distributed/CMakeLists.txt, transformer_engine/common/CMakeLists.txt
- Sampled source files: transformer_engine/common/cast/core/grouped_tma_workspace.h, .github/actions/build-pytorch-wheel/build.sh, .github/scripts/check_for_ngc_images.sh, benchmarks/attention/benchmark_attention.py
- Git tree state: captured
- Evidence fingerprint: 2c6770d65c6a4a23208b5acb69918d5d5e08e9a9ae534a01bf9ec924d5b67b0c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
