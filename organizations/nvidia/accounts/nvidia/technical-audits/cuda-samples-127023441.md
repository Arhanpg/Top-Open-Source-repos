# NVIDIA/cuda-samples

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cuda-samples
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:07:07+00:00

## Project purpose

Samples for CUDA Developers which demonstrates features in CUDA Toolkit. This version supports CUDA Toolkit 13.5.

## Why this project is used

Samples for CUDA Developers which demonstrates features in CUDA Toolkit

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Cuda, C, Python, CMake, LLVM, GLSL, HLSL, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cuda-core, cuda-python, cupy-cuda13x, numpy
- Build/package tools: CMake configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cpp/2_Concepts_and_Techniques/MC_EstimatePiInlineP/src/main.cpp, cpp/2_Concepts_and_Techniques/MC_EstimatePiInlineQ/src/main.cpp, cpp/2_Concepts_and_Techniques/MC_EstimatePiP/src/main.cpp, cpp/2_Concepts_and_Techniques/MC_EstimatePiQ/src/main.cpp

## Setup and usage

- Installation Path Structure: The installation system automatically organizes samples into a structured directory layout based on:
- Installation Path Structure: - **Target Architecture**: ${CMAKE_SYSTEM_PROCESSOR}, e.g. x64, aarch64, amd64, etc.
- Installation Path Structure: - **Target OS**: linux, windows, darwin, qnx
- Installation Path Structure: - **Build Type**: release, debug, etc.
- Installation Path Structure: The default installation path is: build/bin/${TARGET_ARCH}/${TARGET_OS}/${BUILD_TYPE}
- Installation Path Structure: - Linux x86_64 Release: build/bin/x64/linux/release
- Installation Path Structure: - Linux aarch64 Release: build/bin/aarch64/linux/release
- Installation Path Structure: - Windows amd64 Release: build/bin/amd64/windows/release

## Limitations and caveats

- Platform-Specific Samples: Some CUDA samples are specific to certain platforms, and require passing flags into CMake to enable. In particular, we define the following platform-specific flags:
- Platform-Specific Samples: * BUILD_TEGRA - for Tegra-specific samples
- Platform-Specific Samples: To build these samples, set the variables either on the command line or through your CMake GUI. For example:
- Platform-Specific Samples: cmake -DBUILD_TEGRA=True ..
- Native Building on Tegra Platforms: Build on the Tegra device itself (Jetson L4T or Drive OS Linux). Do not pass a CMake toolchain file; the compilers on the board already target aarch64 Linux. Cross compilation from x86 is covered in the Automotive Linux and QNX sections below.
- Native Building on Tegra Platforms: Ensure that CMake (version 3.20 or later) and the CUDA toolkit are installed on the device. Then, from the repository root:
- Native Building on Tegra Platforms: mkdir build && cd build
- Native Building on Tegra Platforms: cmake .. -DBUILD_TEGRA=True \

## Evidence and provenance

- README: https://github.com/NVIDIA/cuda-samples/blob/master/README.md
- README SHA: 27a18af88135567affcf7cb3ca8cb42aafd3f2d5
- Manifests: CMakeLists.txt, pyproject.toml, cpp/CMakeLists.txt, python/requirements.txt, cpp/0_Introduction/CMakeLists.txt, cpp/10_Safety/CMakeLists.txt
- Sampled source files: cpp/2_Concepts_and_Techniques/MC_EstimatePiInlineP/src/main.cpp, cpp/2_Concepts_and_Techniques/MC_EstimatePiInlineQ/src/main.cpp, cpp/2_Concepts_and_Techniques/MC_EstimatePiP/src/main.cpp, cpp/2_Concepts_and_Techniques/MC_EstimatePiQ/src/main.cpp
- Git tree state: captured
- Evidence fingerprint: 6e58b0791b80121063bce96c6dfe2287b09d90a0328c93b187d65b9cae11148e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
