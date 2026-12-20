# NVIDIA/GFMBench-api

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/GFMBench-api
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-20T07:27:34+00:00

## Project purpose

GFMBench-API is an extensible benchmarking suite for assessing genomic foundation models (GFMs) across a diverse set of downstream tasks, including classification, variant effect prediction, and zero-shot evaluation.

## Why this project is used

GFMBench-API offers a unified middleware that decouples genomic foundation model architectures from diverse tasks, standardizes data streams and metrics, & enables users to submit models through a single interface for reproducible evaluation and reporting

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gfmbench_api/__init__.py, gfmbench_api/benchmark_report/__init__.py, gfmbench_api/benchmark_report/benchmark_report.py, gfmbench_api/metrics/__init__.py

## Setup and usage

- Installation: GFMBench-API separates **package dependencies** from **model dependencies**. Model runtimes (Evo2, Nucleotide Transformer, DNABERT2, etc.) are maintained by their own projects and are not bundled into the core package.
- Installation: 1. Create a virtual environment (choose one option):
- Installation: **Option A: Using pip (venv)**
- Installation: python -m venv gfmbench_env
- Installation: source gfmbench_env/bin/activate # On Windows: gfmbench_env\Scripts\activate
- Installation: **Option B: Using conda**
- Installation: conda create -n gfmbench_env python=3.11
- Installation: conda activate gfmbench_env

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/GFMBench-api/blob/main/README.md
- README SHA: 3277ff919abc4db1c5213f77171d87004311af7d
- Manifests: none
- Sampled source files: gfmbench_api/__init__.py, gfmbench_api/benchmark_report/__init__.py, gfmbench_api/benchmark_report/benchmark_report.py, gfmbench_api/metrics/__init__.py
- Git tree state: captured
- Evidence fingerprint: 901dc109e761d975718470f960b96a878653bb7da619ef003293dd5123e12a3d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
