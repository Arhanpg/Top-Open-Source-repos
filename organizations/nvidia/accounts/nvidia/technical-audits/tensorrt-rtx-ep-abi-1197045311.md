# NVIDIA/TensorRT-RTX-EP-ABI

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/TensorRT-RTX-EP-ABI
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:53:10+00:00

## Project purpose

The NVIDIA TensorRT RTX Execution Provider (EP) is an inference deployment solution designed specifically for NVIDIA RTX GPUs, optimized for client-centric use cases. It is built as a standalone plugin that implements the ORT Plugin EP ABI and leverages TensorRT for RTX to accelerate ONNX models on RTX GPUs (Ampere and later).

## Why this project is used

The NVIDIA TensorRT RTX Execution Provider (EP) is an inference deployment solution designed specifically for NVIDIA RTX GPUs, optimized for client-centric use cases.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, CMake, C, Linker Script
- Frameworks/libraries: Unknown / not established
- Dependency names: Sphinx, myst-parser, sphinx-rtd-theme
- Build/package tools: CMake configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/clip_bound_compatibility.cc, src/clip_bound_compatibility.h, src/cuda_graph.cc, src/cuda_graph.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/TensorRT-RTX-EP-ABI/blob/main/README.md
- README SHA: 83ebf25b80e9f80c6a6d3cbf07490009b9f5549b
- Manifests: CMakeLists.txt, docs/requirements.txt, python/pyproject.toml, python/setup.py, tests/CMakeLists.txt, examples/cxx/CMakeLists.txt
- Sampled source files: src/clip_bound_compatibility.cc, src/clip_bound_compatibility.h, src/cuda_graph.cc, src/cuda_graph.h
- Git tree state: captured
- Evidence fingerprint: 7aabea7c1312f9294113da9982028a651c861812ad4ae17a2bcdd55b7f9e4d4d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
