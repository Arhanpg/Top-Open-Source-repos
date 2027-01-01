# NVIDIA/nv-bmc-shmem

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nv-bmc-shmem
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:05:03+00:00

## Project purpose

Author: Chinmay Shripad Hegde Rohit Pai

## Why this project is used

Shared memory IPC on BMC

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Meson
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/config_json_reader.cpp, lib/error_logger.cpp, lib/impl/config_json_reader.hpp, lib/impl/error_logger.hpp

## Setup and usage

No setup information established.

## Limitations and caveats

- Add platform specific shared memory mapping file: FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
- Add platform specific shared memory mapping file: SRC_URI:append = " file://shm_mapping.json"
- Add platform specific shared memory mapping file: do_install:append() {
- Add platform specific shared memory mapping file: install -m 0644 ${WORKDIR}/shm_mapping.json ${D}${datadir}/nvshmem

## Evidence and provenance

- README: https://github.com/NVIDIA/nv-bmc-shmem/blob/develop/README.md
- README SHA: 0f35cb53c21689ff2617361cc1414ebc855834b7
- Manifests: none
- Sampled source files: lib/config_json_reader.cpp, lib/error_logger.cpp, lib/impl/config_json_reader.hpp, lib/impl/error_logger.hpp
- Git tree state: captured
- Evidence fingerprint: d1c5d4a86f47c56c50653ba40da2355cbb5a6069797f1345ec1f45a253a3e865

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
