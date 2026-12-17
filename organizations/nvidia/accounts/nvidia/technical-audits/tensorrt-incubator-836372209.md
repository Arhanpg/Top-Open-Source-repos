# NVIDIA/TensorRT-Incubator

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/TensorRT-Incubator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:35:02+00:00

## Project purpose

This repository includes experimental projects related to TensorRT. Each project is contained in its own subdirectory; see the READMEs there for more details.

## Why this project is used

Experimental projects related to TensorRT

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: MLIR, C++, Python, Jupyter Notebook, CMake, C, Shell, HTML, Dockerfile, Lua
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, apache-tvm-ffi, black, click, colored, datasets, einops, flax, librosa, lit, matplotlib, ml_dtypes, mlir-tensorrt-compiler, mlir-tensorrt-runtime, nanobind, numpy, nvidia-cuda-runtime-cu12, nvidia-ml-py, nvtx, openpyxl, pandas, psutil, pyarrow, pybind11, pytest, pytest-xdist, sh, soundfile, tensorrt-cu12, torch, torchvision, tqdm, transformers
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mlir-tensorrt/compiler/lib/Analysis/AliasAnalysis.cpp, mlir-tensorrt/compiler/lib/Backends/Host/HostBackend.cpp, mlir-tensorrt/compiler/lib/Backends/Host/Passes.cpp, mlir-tensorrt/compiler/lib/Backends/Kernel/KernelBackend.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/TensorRT-Incubator/blob/main/README.md
- README SHA: 170de4c97fecbebface0b74221ed1f03a8520c22
- Manifests: mlir-tensorrt/CMakeLists.txt, mlir-tensorrt/pyproject.toml, tripy/Dockerfile, tripy/pyproject.toml, tripy/setup.py, mlir-tensorrt/common/CMakeLists.txt
- Sampled source files: mlir-tensorrt/compiler/lib/Analysis/AliasAnalysis.cpp, mlir-tensorrt/compiler/lib/Backends/Host/HostBackend.cpp, mlir-tensorrt/compiler/lib/Backends/Host/Passes.cpp, mlir-tensorrt/compiler/lib/Backends/Kernel/KernelBackend.cpp
- Git tree state: captured
- Evidence fingerprint: a94e79142319907a6e8dd03400ff498dbd558cc9abf4131604b60254cb864d05

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
