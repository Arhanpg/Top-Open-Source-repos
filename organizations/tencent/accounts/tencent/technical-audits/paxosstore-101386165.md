# Tencent/paxosstore

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/paxosstore
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:36:36+00:00

## Project purpose

PaxosStore ===========

## Why this project is used

PaxosStore has been deployed in WeChat production for more than two years, providing storage services for the core businesses of WeChat backend. Now PaxosStore is running on thousands of machines, and is able to afford billions of peak TPS.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Makefile, Starlark, CMake, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: certain/src/async_queue_mng.cc, certain/src/async_queue_mng.h, certain/src/async_queue_mng_test.cc, certain/src/catchup_worker.cc

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/paxosstore/blob/master/README.md
- README SHA: 911218851b9d783677ffa4ec28184934696f05f8
- Manifests: certain/Makefile, paxoskv/CMakeLists.txt, paxoskv/comm/CMakeLists.txt, paxoskv/core/CMakeLists.txt, paxoskv/core/Makefile, paxoskv/dbcomm/CMakeLists.txt
- Sampled source files: certain/src/async_queue_mng.cc, certain/src/async_queue_mng.h, certain/src/async_queue_mng_test.cc, certain/src/catchup_worker.cc
- Git tree state: captured
- Evidence fingerprint: 8af183a61bac04a75442dabf0c208b20517077ed94da0ab90c10728c12dc23d5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
