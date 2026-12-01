# NVIDIA/GPUStressTest

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/GPUStressTest
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:20:07+00:00

## Project purpose

To build gst in Linux, edit the CMakeLists.txt and set the location of CUDA (default /usr/local/cuda) and the path to your local gst repository: e.g. set(CUDA_HOME "/usr/local/cuda" CACHE STRING "" FORCE) set(GPUStressTest_HOME "/home/dfisk/GPUStressTest" CACHE STRING "" FORCE) There is one command line argument to gst: -T=n where n is the loop count. (default is -T=10) This determines how long each test runs, up to 600 seconds at which point the hang detection is triggered and the test aborts.

## Why this project is used

GPU Stress Test is a tool to stress the compute engine of NVIDIA Tesla GPU’s by running a BLAS matrix multiply using different data types. It can be compiled and run on both Linux and Windows.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Cuda, C, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Docker/build_0.sh, Docker/build_1.sh, Docker/build_nodriver_0.sh, Docker/populate_software.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/GPUStressTest/blob/main/README.md
- README SHA: 0baebbb626d80a9e49e6a6fc6afb687b0bad39d7
- Manifests: CMakeLists.txt
- Sampled source files: Docker/build_0.sh, Docker/build_1.sh, Docker/build_nodriver_0.sh, Docker/populate_software.sh
- Git tree state: captured
- Evidence fingerprint: 77703c0b956a22799bb468aee2a886b428bbb0a5e9db0c58ed330a8e5b9850bd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
