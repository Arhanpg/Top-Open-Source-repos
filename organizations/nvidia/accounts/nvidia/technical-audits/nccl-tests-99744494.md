# NVIDIA/nccl-tests

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nccl-tests
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:58:18+00:00

## Project purpose

These tests check both the performance and the correctness of NCCL operations.

## Why this project is used

NCCL Tests

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Cuda, C++, Python, C, Makefile, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/common.h, src/control.h, src/control_env.h, src/control_mpi.h

## Setup and usage

- Usage: NCCL tests can run on multiple processes, multiple threads, and multiple CUDA devices per thread. With MPI, the number of processes is managed by MPI and is therefore not passed to the tests as an argument. NCCL_COMM_ID is required for non-MPI multi-process launches; supply process count and rank through NCCL_TESTS_COMM_NRANKS and NCCL_TESTS_COMM_R

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nccl-tests/blob/master/README.md
- README SHA: dc77f6165cfcac13092588aca5427fa7e2a59397
- Manifests: CMakeLists.txt, Makefile, os/CMakeLists.txt, os/Makefile, src/CMakeLists.txt, src/Makefile
- Sampled source files: src/common.h, src/control.h, src/control_env.h, src/control_mpi.h
- Git tree state: captured
- Evidence fingerprint: 3e5147235d73522394dc9efacb9dbac58af1f9b212f283250134bef78d9382bb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
