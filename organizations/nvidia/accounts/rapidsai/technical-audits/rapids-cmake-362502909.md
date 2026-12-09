# rapidsai/rapids-cmake

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/rapids-cmake
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:51:36+00:00

## Project purpose

This is a collection of CMake modules that are useful for all CUDA RAPIDS projects. By sharing the code in a single place it makes rolling out CMake fixes easier.

## Why this project is used

This is a collection of CMake modules that are useful for all CUDA RAPIDS projects. By sharing the code in a single place it makes rolling out CMake fixes easier.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: CMake, C++, Shell, Cuda, C, Cython
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: testing/cmake/write_git_revision-custom-prefix/main.cpp, testing/cmake/write_git_revision-dirty/main.cpp, testing/cmake/write_git_revision-embed/main.cpp, testing/cmake/write_git_revision-no-git/main.cpp

## Setup and usage

- Installation: The rapids-cmake module is designed to be acquired via CMake's [Fetch
- Installation: Content](https://cmake.org/cmake/help/latest/module/FetchContent.html) into your project.
- Installation: cmake_minimum_required(...)
- Installation: if(NOT EXISTS ${CMAKE_CURRENT_BINARY_DIR}/ _RAPIDS.cmake)
- Installation: file(DOWNLOAD https://raw.githubusercontent.com/rapidsai/rapids-cmake/main/RAPIDS.cmake
- Installation: ${CMAKE_CURRENT_BINARY_DIR}/ _RAPIDS.cmake)
- Installation: include(${CMAKE_CURRENT_BINARY_DIR}/ _RAPIDS.cmake)
- Installation: include(rapids-cmake)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/rapids-cmake/blob/main/README.md
- README SHA: a0fea17c8cb3704b02c70bf53ae86d2d349d32ea
- Manifests: CMakeLists.txt, pyproject.toml, docs/Makefile, testing/CMakeLists.txt, examples/conda-support/CMakeLists.txt, examples/cuda-features/CMakeLists.txt
- Sampled source files: testing/cmake/write_git_revision-custom-prefix/main.cpp, testing/cmake/write_git_revision-dirty/main.cpp, testing/cmake/write_git_revision-embed/main.cpp, testing/cmake/write_git_revision-no-git/main.cpp
- Git tree state: captured
- Evidence fingerprint: 0c39d171d4ecb4d92860445785ae2dabff7413dd11fbb87e83fbe741b94e5fad

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
