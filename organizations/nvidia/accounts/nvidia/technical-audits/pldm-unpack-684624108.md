# NVIDIA/PLDM-unpack

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/PLDM-unpack
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:56:03+00:00

## Project purpose

> SPDX-FileCopyrightText: Copyright (c) 2023-2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. > > SPDX-License-Identifier: MIT

## Why this project is used

Tool to unpack or parse PLDM (Platform Level Data Model v1.3.0 or lesser) firmware update files.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: fwpkg_unpack.py

## Setup and usage

- Usage: The tool supports the following options:
- Usage: usage: python3 fwpkg_unpack.py --help
- Usage: usage: fwpkg-unpack [-h] [--unpack] [--show_pkg_content] [--show_all_metadata] [--dump_builder_json] [--outdir OUTDIR] [--version] [--verbose] [file]
- Usage: NVIDIA fwpkg-unpack v4.1.4 The firmware package unpack tool performs parsing of the firmware package and unpacking. The unpacker will extract all firmware images
- Usage: from the package and create bin files for each.
- Usage: positional arguments:
- Usage: file Provide firmware package filename to unpack.
- Usage: -h, --help show this help message and exit

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/PLDM-unpack/blob/main/README.md
- README SHA: 296acb923f631a166585d60a2ef89c6d3010fded
- Manifests: none
- Sampled source files: fwpkg_unpack.py
- Git tree state: captured
- Evidence fingerprint: 74107e2e3d25668760c6740d246b2a85b025825b3dca7f482094e3f2dfbc601c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
