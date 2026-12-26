# NVIDIA/gds-nvidia-fs

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/gds-nvidia-fs
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:35:39+00:00

## Project purpose

GPUDirect Storage kernel driver to read/write data from supported storage using cufile APIs

## Why this project is used

NVIDIA GPUDirect Storage Driver

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/create_nv.symvers.sh, src/nvfs-batch.c, src/nvfs-batch.h, src/nvfs-core.c

## Setup and usage

- Build and installation: $ export CONFIG_MOFED_VERSION=$(ofed_info -s | cut -d '-' -f 2)
- Build and installation: $ sudo insmod nvidia-fs.ko

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/gds-nvidia-fs/blob/master/README.md
- README SHA: 61d7379cdde580115306eee0aac2e03d0be8faa0
- Manifests: src/Makefile
- Sampled source files: src/create_nv.symvers.sh, src/nvfs-batch.c, src/nvfs-batch.h, src/nvfs-core.c
- Git tree state: captured
- Evidence fingerprint: cc09deee2bb6e5b447f3e0a4fd87a91093805682c95d6194e9b328e91400b4bb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
