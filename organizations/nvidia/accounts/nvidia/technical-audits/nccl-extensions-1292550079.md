# NVIDIA/nccl-extensions

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nccl-extensions
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:56:58+00:00

## Project purpose

NCCL Extensions is a repository of communication patterns for AI use cases, built on top of NCCL device and host APIs. It speeds up tensor communication for workloads like MoE token shuffle and reinforcement learning weight rollout.

## Why this project is used

Communication patterns for AI, built on top of NCCL device and host APIs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Cuda, C++, Python, Cython, C, Makefile, Shell, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nccl_m2n/src/m2n_checked_math.h, nccl_m2n/src/m2n_checks.h, nccl_m2n/src/m2n_config.cc, nccl_m2n/src/m2n_connector.cc

## Setup and usage

- Installation: Prebuilt Python wheels are available from
- Installation: PyPI for Linux on x86-64 and
- Installation: aarch64, with CPython 3.10 through 3.14.
- Installation: Choose the extra matching your CUDA major version:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nccl-extensions/blob/main/README.md
- README SHA: eaa60ea0c40774ffd6f616d1832ad53f4a16049d
- Manifests: Makefile, nccl_ep/CMakeLists.txt, nccl_ep/Makefile, nccl_ft/Makefile, nccl_m2n/CMakeLists.txt, nccl_m2n/Makefile
- Sampled source files: nccl_m2n/src/m2n_checked_math.h, nccl_m2n/src/m2n_checks.h, nccl_m2n/src/m2n_config.cc, nccl_m2n/src/m2n_connector.cc
- Git tree state: captured
- Evidence fingerprint: 013d9fcc580711f182156b1651f80d6675a2b7f4e50c8504fbf9cced7ec3b109

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
