# NVIDIA/cudnn-frontend

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cudnn-frontend
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:26:03+00:00

## Project purpose

**cuDNN Frontend** is NVIDIA's modern, open-source entry point to the cuDNN library and a growing collection of high-performance open-source kernels — scaled dot-product attention (**SDPA / Flash Attention**), grouped GEMM fusions for **Mixture-of-Experts (MoE)** training, fused normalization + activation, and more.

## Why this project is used

cuDNN Frontend is NVIDIA's modern, open-source entry point to the cuDNN library and a growing collection of high-performance open-source kernels.

## Core features

- **Unified Graph API:** Create reusable, persistent cudnn_frontend::graph::Graph objects to describe complex subgraphs.: **Unified Graph API:** Create reusable, persistent cudnn_frontend::graph::Graph objects to describe complex subgraphs.
  - Evidence: README.md#Key Features
- **Ease of Use:** Simplified C++ and Python bindings (via nanobind) that abstract away the boilerplate of the backend API.: **Ease of Use:** Simplified C++ and Python bindings (via nanobind) that abstract away the boilerplate of the backend API.
  - Evidence: README.md#Key Features
- **Performance:** Built-in autotuning and support for the latest NVIDIA GPU architectures.: **Performance:** Built-in autotuning and support for the latest NVIDIA GPU architectures.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, Cuda, C++, Lean, C, CMake, Standard ML, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-tvm-ffi, black, clang-format, cuda-python, jupyter, looseversion, nanobind, numpy, nvidia-cutlass-dsl, pytest, pytest-xdist
- Build/package tools: CMake configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aot/attention/src/aot_attention.cpp, aot/attention/src/assert_guard.h, aot/attention/src/decode_q8_q4.h, aot/attention/src/runtime_shim.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cudnn-frontend/blob/develop/README.md
- README SHA: 886f7ce3a742a6719daf49872f4437fe85f54f9b
- Manifests: CMakeLists.txt, pyproject.toml, requirements.txt, setup.py, aot/CMakeLists.txt, python/CMakeLists.txt
- Sampled source files: aot/attention/src/aot_attention.cpp, aot/attention/src/assert_guard.h, aot/attention/src/decode_q8_q4.h, aot/attention/src/runtime_shim.cpp
- Git tree state: captured
- Evidence fingerprint: 8e9d1b0020dc8050dca90968fb002df0c6c33d700ecaef51e3a5994aff785825

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
