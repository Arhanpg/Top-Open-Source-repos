# NVIDIA/multi-gpu-programming-models

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/multi-gpu-programming-models
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:46:26+00:00

## Project purpose

This project implements the well known multi GPU Jacobi solver with different multi GPU Programming Models:

## Why this project is used

Examples demonstrating available options to program multiple GPUs in a single node or a cluster

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Cuda, C++, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bench.sbatch.sh, bench.sh, mpi/jacobi.cpp, mpi_overlap/jacobi.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/multi-gpu-programming-models/blob/master/README.md
- README SHA: 4a1f9ebf22935de77db244a885eac008027e865d
- Manifests: mpi/Makefile, mpi_overlap/Makefile, multi_node_p2p/Makefile, multi_threaded_copy/Makefile, multi_threaded_copy_overlap/Makefile, multi_threaded_p2p/Makefile
- Sampled source files: bench.sbatch.sh, bench.sh, mpi/jacobi.cpp, mpi_overlap/jacobi.cpp
- Git tree state: captured
- Evidence fingerprint: 80ae2cbc6482002391146368ae893c6004a740cc6e633c888c57914a32a40c93

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
