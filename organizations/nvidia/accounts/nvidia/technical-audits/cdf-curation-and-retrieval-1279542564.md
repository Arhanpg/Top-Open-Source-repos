# NVIDIA/cdf-curation-and-retrieval

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cdf-curation-and-retrieval
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:21:33+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

PAIDF Curation and Retrieval turns raw video and image collections into training-ready datasets. It runs NVIDIA Cosmos Curator for splitting, filtering, captioning, embedding, deduplication, and sharding, and NVIDIA TAO Data Services for data mining, nearest-neighbor retrieval, and distribution matching.

## Core features

- **Curate video and image** with Cosmos Curator: split, caption, classify,: **Curate video and image** with Cosmos Curator: split, caption, classify,
  - Evidence: README.md#What It Does
- **Generate embeddings and mine**: CLIP/SigLIP image and text embeddings,: **Generate embeddings and mine**: CLIP/SigLIP image and text embeddings,
  - Evidence: README.md#What It Does
- **Hand off deterministically** from Curator embedding parquets (Cosmos-Embed1: **Hand off deterministically** from Curator embedding parquets (Cosmos-Embed1
  - Evidence: README.md#What It Does
- **Index and search curated video** with Cosmos Dataset Search (Path D): ingest: **Index and search curated video** with Cosmos Dataset Search (Path D): ingest
  - Evidence: README.md#What It Does
- **Stay reproducible**: image tags pinned in the Makefile / .env, integration logic: **Stay reproducible**: image tags pinned in the Makefile / .env, integration logic
  - Evidence: README.md#What It Does

## Technology stack

- Languages: Python, Makefile, Standard ML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: click, matplotlib, numpy, pandas, pyarrow, pyyaml, requests, scikit-learn
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: apps/cli/__main__.py, adapters/__init__.py, adapters/cosmos_curator/__init__.py, adapters/cosmos_curator/caption_export.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cdf-curation-and-retrieval/blob/main/README.md
- README SHA: 0d8181f2e9a1a4ca50f4a73b5d29dfdeb94da4e1
- Manifests: Makefile, pyproject.toml
- Sampled source files: apps/cli/__main__.py, adapters/__init__.py, adapters/cosmos_curator/__init__.py, adapters/cosmos_curator/caption_export.py
- Git tree state: captured
- Evidence fingerprint: 69919339f6510a6a2508879ec87e83fa9f73c6144996baef383d16ffcb66d7f2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
