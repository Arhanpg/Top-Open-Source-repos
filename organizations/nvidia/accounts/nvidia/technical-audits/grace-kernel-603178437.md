# NVIDIA/grace-kernel

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/grace-kernel
- Default branch: grace-kernel-6.1.y
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:07:51+00:00

## Project purpose

> [!IMPORTANT] > As of 2026-10-15 this repository is deprecated and is no longer maintained. > It was published to share Grace bring-up patches while they were awaiting > upstream. It has not been updated since July 2023. > > Do not use this tree for new work. For NVIDIA server / BaseOS linux-nvidia > kernels, see https://github.com/NVIDIA/NV-Kernels. For current Grace support, > use upstream Linux. > > This repository will be archived (read-only).

## Why this project is used

Upstream Kernel with Grace upstream pending patches for partners. Patches include any bug fixes during Grace production while they await upstreaming.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Assembly, Shell, Makefile, Python, Perl, Rust, C++, SmPL, Yacc, Roff, Lex, Awk, UnrealScript, Linker Script, Gherkin, M4, MATLAB, Clojure, XS, sed
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: drivers/net/ethernet/mellanox/mlx5/core/main.c, arch/alpha/boot/main.c, arch/powerpc/boot/main.c, arch/riscv/kvm/main.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/grace-kernel/blob/grace-kernel-6.1.y/README.md
- README SHA: 32493dd10ad338b41f023c48fb8818009c67b460
- Manifests: Makefile, block/Makefile, certs/Makefile, crypto/Makefile, Documentation/Makefile, drivers/Makefile
- Sampled source files: drivers/net/ethernet/mellanox/mlx5/core/main.c, arch/alpha/boot/main.c, arch/powerpc/boot/main.c, arch/riscv/kvm/main.c
- Git tree state: captured
- Evidence fingerprint: d8fd067bbf32e6bc32feb81f386772217e56d2e995f2d8c31851d4642f62c12a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
