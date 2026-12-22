# NVIDIA/attestation-sdk

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/attestation-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:26:13+00:00

## Project purpose

The workflow runs existing SDK tests in normal, ASan, TSan, and UBSan builds. Each job uploads its test results and CTest log when available.

## Why this project is used

C++ SDK that provides resources for implementing and validating Trusted Computing Solutions on NVIDIA hardware

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Rust, CMake, Open Policy Agent, Python, Shell, Makefile, Standard ML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Cargo manifest, CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nv-attestation-cli/src/main.cpp, nv-attestation-sdk-rust/nv-attestation-sdk-sys/src/lib.rs, nv-attestation-sdk-rust/nv-attestation-sdk/src/lib.rs, nv-attestation-sdk-cpp/unit-tests/main.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/attestation-sdk/blob/main/.github/README.md
- README SHA: ff15d8a4ee1cafe73343332f73a0d9e7b35b09df
- Manifests: dev/Dockerfile, nv-attestation-cli/CMakeLists.txt, nv-attestation-cli/Makefile, nv-attestation-sdk-cpp/CMakeLists.txt, nv-attestation-sdk-cpp/Makefile, nv-attestation-sdk-rust/Cargo.toml
- Sampled source files: nv-attestation-cli/src/main.cpp, nv-attestation-sdk-rust/nv-attestation-sdk-sys/src/lib.rs, nv-attestation-sdk-rust/nv-attestation-sdk/src/lib.rs, nv-attestation-sdk-cpp/unit-tests/main.cpp
- Git tree state: captured
- Evidence fingerprint: 97d55e1b3e6dd7888deae9023369759eba5adae4c00a4177794f53d584c55c1a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
