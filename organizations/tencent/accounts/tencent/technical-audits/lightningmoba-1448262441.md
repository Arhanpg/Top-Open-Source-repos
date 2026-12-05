# Tencent/LightningMoBA

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/LightningMoBA
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:00:58+00:00

## Project purpose

Paper | Main Results | Installation | Usage | Benchmarks | Citation

## Why this project is used

Accelerating Mixture of Block Attention via Dynamic Routing, KV-Centric Execution and Runtime Pipelining

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Cuda, Python, CMake, C, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: cuda-python, networkx, numpy, pydot, scipy, treelib
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: csrc/cutlass/tools/profiler/src/main.cpp, csrc/cutlass/tools/library/src/block_scaled_gemm_operation_3x.hpp, csrc/cutlass/tools/library/src/blockwise_gemm_operation_3x.hpp, csrc/cutlass/tools/library/src/conv2d_operation.h

## Setup and usage

- 2. Installation: Clone the repository:
- 2. Installation: git clone https://github.com/Tencent/LightningMoBA.git
- 2. Installation: With CUDA-enabled PyTorch installed in your active environment, install the build dependencies and compile the package from the repository root:
- 2. Installation: python -m pip install setuptools wheel ninja packaging psutil
- 2. Installation: MAX_JOBS=2 python -m pip install --no-build-isolation -e '.[test]'
- 2. Installation: The [test] extra includes the test dependencies. Use the same Python environment for installation, examples, and tests.
- 2. Installation: The package is imported as lightning_moba; its compiled extension is lightning_moba_cuda. The shared extension includes block8 CUDA attention, so there is no separate block8 library to compile at runtime.
- 2. Installation: MAX_JOBS limits build parallelism. The default CUDA targets are 80;90a; LIGHTNING_MOBA_CUDA_ARCHS overrides this list and NVCC_THREADS controls compiler threads. For an SM90-only build, set LIGHTNING_MOBA_CUDA_ARCHS='90a' before installation. Rebuild the extension when changing PyTorch, CUDA, or the C++ ABI.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/LightningMoBA/blob/main/README.md
- README SHA: 56f1fb1fbad59f5425813f93e5fb3f898403c588
- Manifests: Makefile, setup.py, lightning_moba/pyproject.toml, tests/pyproject.toml, csrc/cutlass/CMakeLists.txt, csrc/cutlass/pyproject.toml
- Sampled source files: csrc/cutlass/tools/profiler/src/main.cpp, csrc/cutlass/tools/library/src/block_scaled_gemm_operation_3x.hpp, csrc/cutlass/tools/library/src/blockwise_gemm_operation_3x.hpp, csrc/cutlass/tools/library/src/conv2d_operation.h
- Git tree state: captured
- Evidence fingerprint: 827662a197d51b689595b1564cdd76debb0855778c2042b7aa74f67fe71b20e0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
