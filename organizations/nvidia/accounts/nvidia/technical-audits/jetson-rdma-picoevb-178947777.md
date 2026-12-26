# NVIDIA/jetson-rdma-picoevb

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/jetson-rdma-picoevb
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:21:15+00:00

## Project purpose

This repository provides a minimal hardware-based demonstration of GPUDirect RDMA. This feature allows a PCIe device to directly access CUDA memory, thus allowing zero-copy sharing of data between CUDA and a PCIe device.

## Why this project is used

Minimal HW-based demo of GPUDirect RDMA on NVIDIA Jetson AGX Xavier running L4T

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Tcl, C, Verilog, Shell, Cuda, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: client-applications/build-for-jetson-drive-igpu-native.sh, client-applications/build-for-jetson-drive-igpu-on-pc.sh, client-applications/build-for-pc-native.sh, client-applications/rdma-malloc-c2h-perf.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/jetson-rdma-picoevb/blob/master/README.md
- README SHA: 50947a84c744d91ca0a2bf1d40b80787aba639b1
- Manifests: client-applications/Makefile, kernel-module/Makefile
- Sampled source files: client-applications/build-for-jetson-drive-igpu-native.sh, client-applications/build-for-jetson-drive-igpu-on-pc.sh, client-applications/build-for-pc-native.sh, client-applications/rdma-malloc-c2h-perf.c
- Git tree state: captured
- Evidence fingerprint: 82d9533362219b34c84390560812dc7014ac1c4f5540705849c60b1c59ca984c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
