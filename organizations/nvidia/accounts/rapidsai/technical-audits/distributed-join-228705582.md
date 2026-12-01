# rapidsai/distributed-join

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/distributed-join
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:49:40+00:00

## Project purpose

This proof-of-concept repo implements the distributed repartitioned join algorithm. The algorithm consists of three steps: 1. Hash partition: reorder input tables into partitions based on the hash values of the key columns. 2. All-to-all communication: send each partition to the corresponding MPI rank so that rows with the same hash values end up in the same rank. 3. Local join: each MPI rank performs local join independently.

## Why this project is used

This proof-of-concept repo implements the distributed repartitioned join algorithm. The algorithm consists of three steps: 1. Hash partition: reorder input tables into partitions based on the hash values of the key columns. 2. All-to-all communication: send each partition to the corresponding MPI rank so that rows with the same hash values end up in the same rank. 3. Local join: each MPI rank performs local join independently.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Cuda, CMake, Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/all_to_all_comm.cpp, src/all_to_all_comm.hpp, src/communicator.cpp, src/communicator.hpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/distributed-join/blob/main/README.md
- README SHA: 0cdbcab2bdc5d92a2939e1083e0d90ba825d0aaf
- Manifests: CMakeLists.txt, Dockerfile, benchmark/CMakeLists.txt, src/CMakeLists.txt, test/CMakeLists.txt
- Sampled source files: src/all_to_all_comm.cpp, src/all_to_all_comm.hpp, src/communicator.cpp, src/communicator.hpp
- Git tree state: captured
- Evidence fingerprint: 894c726a156f49ee05ce39d4b92ace35e266652558ec1c2ed9c965ca4099598e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
