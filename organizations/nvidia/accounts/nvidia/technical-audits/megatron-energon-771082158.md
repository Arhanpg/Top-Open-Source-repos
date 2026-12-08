# NVIDIA/Megatron-Energon

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Megatron-Energon
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:51:11+00:00

## Project purpose

SPDX-License-Identifier: BSD-3-Clause -->

## Why this project is used

Megatron's multi-modal data loader

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Just, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: braceexpand, click, filetype, mfusepy, multi-storage-client, numpy, pillow, pyyaml, rapidyaml, s3fs, torch, tqdm, webdataset
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/megatron/energon/cli/main.py, src/megatron/energon/__init__.py, src/megatron/energon/av/__init__.py, src/megatron/energon/av/av_data.py

## Setup and usage

- Quickstart: **Megatron Energon** is a pip-installable python package that offers
- Quickstart: - dataset-related classes that you can import in your project
- Quickstart: - a command line utility for data preprocessing and conversion
- Quickstart: This document is just a quick start. Please also check out the documentation.
- Installation: To install the latest stable version:
- Installation: pip install megatron-energon
- Installation: Or to install the current development version:
- Installation: pip install git+https://github.com/NVIDIA/Megatron-Energon.git

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/Megatron-Energon/blob/develop/README.md
- README SHA: 828fce7d4e35593c137d485c49d1a62fd527c011
- Manifests: pyproject.toml, docs/Makefile
- Sampled source files: src/megatron/energon/cli/main.py, src/megatron/energon/__init__.py, src/megatron/energon/av/__init__.py, src/megatron/energon/av/av_data.py
- Git tree state: captured
- Evidence fingerprint: 0d703b4f70ce2ee27eda24a9533ed53a109a285fe813c68407e637d461a2ff8f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
