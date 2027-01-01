# NVIDIA/numba-cuda-mlir

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/numba-cuda-mlir
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:00:16+00:00

## Project purpose

Numba-CUDA-MLIR provides a programming model similar to CUDA C++ in Python. It is evolved from Numba-CUDA, and is intended to be compatible with Numba-CUDA kernels.

## Why this project is used

repo for Numba-CUDA-MLIR

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, C, MLIR, Shell, CMake, Cuda, Makefile, PowerShell, HTML, LLVM TableGen
- Frameworks/libraries: Unknown / not established
- Dependency names: cuda-bindings, cuda-core, cuda-pathfinder, numpy, typing-extensions
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cext/mlir-llvm70/lib/CAPI.cpp, cext/mlir-llvm70/lib/Dialect/LLVM70Dialect.cpp, cext/mlir-llvm70/lib/LibNVVMCompiler.cpp, cext/mlir-llvm70/lib/LLVM70IRBuilder.cpp

## Setup and usage

- Quick Start: pip install numba-cuda-mlir[cu13] # or [cu12] if using CUDA 12
- Quick Start: Writing and executing a simple vector add kernel:
- Quick Start: from numba_cuda_mlir import cuda
- Quick Start: def vector_add(a, b, out):
- Quick Start: a = np.ones(n, dtype=np.float32)
- Quick Start: b = np.ones(n, dtype=np.float32)
- Quick Start: out = np.zeros(n, dtype=np.float32)
- Quick Start: threads_per_block = 256

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/numba-cuda-mlir/blob/main/README.md
- README SHA: dffba50778395b514ae5b7113c3508d3ddbc7e02
- Manifests: CMakeLists.txt, pyproject.toml, setup.py, cext/CMakeLists.txt, docs/Makefile, cext/helperlib/CMakeLists.txt
- Sampled source files: cext/mlir-llvm70/lib/CAPI.cpp, cext/mlir-llvm70/lib/Dialect/LLVM70Dialect.cpp, cext/mlir-llvm70/lib/LibNVVMCompiler.cpp, cext/mlir-llvm70/lib/LLVM70IRBuilder.cpp
- Git tree state: captured
- Evidence fingerprint: 3ada45277b0f0d18d00d43c195cfd334cab2f622c9726338c7723e9dc788297d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
