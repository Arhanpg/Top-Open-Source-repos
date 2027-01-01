# NVIDIA/nvbandwidth

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvbandwidth
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:20:35+00:00

## Project purpose

A tool for bandwidth measurements on NVIDIA GPUs.

## Why this project is used

A tool for bandwidth measurements on NVIDIA GPUs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Cuda, CMake, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: common.h, cuda_version_check.cpp, cuda_version_check.h, debian_install.sh

## Setup and usage

- Usage:: Usage: nvbandwidth [options]
- Usage:: A tool for bandwidth measurements on NVIDIA GPUs.
- Usage:: -h, --help shows help message and exits
- Usage:: --version Print nvbandwidth release version and exit
- Usage:: -b, --bufferSize SIZE Memcpy buffer size in MiB [default: 512]
- Usage:: -l, --list List available testcases
- Usage:: -t, --testcase TEST Testcase(s) to run (by name or index)
- Usage:: -p, --testcasePrefixes PREFIX Testcase(s) to run (by prefix)

## Limitations and caveats

- 1. Invalid latency measurements on confidential computing platforms: On platforms with NVIDIA Confidential Computing enabled in a mode which uses bounce buffers for CPU GPU communication, the latency measurements reported by nvbandwidth
- 1. Invalid latency measurements on confidential computing platforms: may be negative or otherwise invalid since cudaEventElapsedTime is unreliable in these modes.
- 1. Invalid latency measurements on confidential computing platforms: This will be addressed with a future CUDA driver update.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvbandwidth/blob/main/README.md
- README SHA: 8b3b5442d58dbb071f39fe3730cf543d6895aad7
- Manifests: CMakeLists.txt
- Sampled source files: common.h, cuda_version_check.cpp, cuda_version_check.h, debian_install.sh
- Git tree state: captured
- Evidence fingerprint: ac8edff56da3c3ca38421faa678247b6a3c5db58ab24365c3115b6150f60b8b5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
