# NVIDIA/dl-lowlat-infer

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/dl-lowlat-infer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:17:14+00:00

## Project purpose

Coding-agent instructions (build constraints, architecture, conventions): see AGENTS.md.

## Why this project is used

Low Latency inference for sliding window LSTMs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Cuda, C++, Python, CMake, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: numpy
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cpp/nvlstm_inf/cuda_error_util.cpp, src/cpp/nvlstm_inf/cuda_error_util.h, src/cpp/nvlstm_inf/DataIterator.h, src/cpp/nvlstm_inf/gdrcopy_stub.h

## Setup and usage

- Installation: You may also specify an installation directory to CMake by passing the CMAKE_INSTALL_PREFIX option like so:
- Installation: cmake -DCMAKE_BUILD_TYPE=Release -DCPU_ARCH=native -DCMAKE_CUDA_ARCHITECTURES="120a-real" -DCMAKE_INSTALL_PREFIX=../../nvLstmInf -B build
- Installation: Then running cd build && make install -j will install the nvLstmInf executable binary and the nvLstmSingleStepGemmTune tool in directory ../../nvLstmInf; add -DINSTALL_PYTHON_TOOLS=ON to install the Python tools of src/python there as well.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/dl-lowlat-infer/blob/main/README.md
- README SHA: 6f6d8b966938d89f564d2e5e20c8c5d7743d7ed8
- Manifests: CMakeLists.txt, pyproject.toml, docker/Dockerfile, docker/Makefile, src/python/CMakeLists.txt, src/python/requirements.txt
- Sampled source files: src/cpp/nvlstm_inf/cuda_error_util.cpp, src/cpp/nvlstm_inf/cuda_error_util.h, src/cpp/nvlstm_inf/DataIterator.h, src/cpp/nvlstm_inf/gdrcopy_stub.h
- Git tree state: captured
- Evidence fingerprint: 28c1bd438ecc9c8f50a7ed74a3fea17cd26c47a99d9cbd676772ba6fd63f0143

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
