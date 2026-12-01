# NVIDIA/Diversity-Sampling

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Diversity-Sampling
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T09:00:46+00:00

## Project purpose

This repository provides a GPU-accelerated implementation of a Coreset sampler.

## Why this project is used

GPU-accelerated algorithm for subsampling datasets while preserving diversity

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: matplotlib, numpy, pandas, scikit-learn, seaborn, torch, tqdm
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/coreset.py, src/plot.py

## Setup and usage

- Quick start: - Start by loading your embeddings matrix, and then define your sampler and its parameters:
- Quick start: from coreset import CoresetSampler
- Quick start: coreset = CoresetSampler(
- Quick start: initialization="dbscan",
- Quick start: dbscan_params={"eps": 0.85, "min_samples": 1000},
- Quick start: - Run the Coreset sampling:
- Quick start: ids = coreset.sample(embeds)
- Quick start: Refer to the notebook Demo_wiki.ipynb for more details !

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/Diversity-Sampling/blob/main/README.md
- README SHA: 0c756844b72bb1bb4463077fa963027e8d387a05
- Manifests: requirements.txt
- Sampled source files: src/coreset.py, src/plot.py
- Git tree state: captured
- Evidence fingerprint: 16a2f7b49fd6e02b5a6de498d081a4ba9f2e1288ff1fece8087e65cee3e6e329

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
