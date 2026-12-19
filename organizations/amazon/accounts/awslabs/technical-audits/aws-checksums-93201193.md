# awslabs/aws-checksums

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-checksums
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:57:36+00:00

## Project purpose

Cross-Platform HW accelerated CRC32c, CRC32, and CRC64 (NVME polynomial) with fallback to efficient SW implementations. C interface with language bindings for each of our SDKs

## Why this project is used

Cross-Platform HW accelerated CRC32c and CRC32 with fallback to efficient SW implementations. C interface with language bindings for each of our SDKs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, CMake, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bin/benchmark/main.c, .builder/actions/clang-tidy.py, format-check.py, include/aws/checksums/checksums.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-checksums/blob/main/README.md
- README SHA: 40d717419b6cf245ee05560f4bfa3ade2c040f85
- Manifests: CMakeLists.txt, tests/CMakeLists.txt, bin/benchmark/CMakeLists.txt
- Sampled source files: bin/benchmark/main.c, .builder/actions/clang-tidy.py, format-check.py, include/aws/checksums/checksums.h
- Git tree state: captured
- Evidence fingerprint: cf5fabfd2b82e3c746c5f648164e709408870aa220be9f5927afc4aaf09e4db7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
