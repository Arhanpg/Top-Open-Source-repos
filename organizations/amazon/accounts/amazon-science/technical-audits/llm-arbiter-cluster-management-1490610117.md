# amazon-science/llm-arbiter-cluster-management

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/llm-arbiter-cluster-management
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:18:37+00:00

## Project purpose

**License:** this project is released under the Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0). You may use, share and adapt it for non-commercial purposes, with attribution. See LICENSE and the License section below.

## Why this project is used

Replication package for "LLM-Guided Cluster Lifecycle Management" (arXiv:2611.17616), an LLM arbiter that decides when to split, merge, retire or create behavioral clusters.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: anthropic, boto3, joblib, kagglehub, matplotlib, numpy, pandas, py7zr, pyarrow, scikit-learn, scipy, sentence-transformers, torch, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lifecycle/__init__.py, lifecycle/arbiter.py, lifecycle/baselines/__init__.py, lifecycle/baselines/full_retrain.py

## Setup and usage

- Quick start: pip install -r requirements.txt # Python 3.12
- Quick start: python scripts/00_download_data.py --yoochoose-archive /path/to/yoochoose-data.7z
- Quick start: python scripts/01_prepare_data.py --dataset all # ~15-20 min CPU, no LLM
- Quick start: python scripts/02_inject_drift.py --dataset all # 15 seeds, ~4 GB on disk, no LLM
- Quick start: python scripts/03_run_experiment.py --dataset all --skip-llm # baselines (~15-45 min per dataset, no LLM)
- Quick start: python scripts/07_compare_to_paper.py # baselines should be EXACT

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/llm-arbiter-cluster-management/blob/main/README.md
- README SHA: 766103cdfff28c96a7f75d0303dcf182f9fb6d99
- Manifests: requirements.txt
- Sampled source files: lifecycle/__init__.py, lifecycle/arbiter.py, lifecycle/baselines/__init__.py, lifecycle/baselines/full_retrain.py
- Git tree state: captured
- Evidence fingerprint: 2c2d22f2b337f7e424167dd2a991dc6ac1559c2240a8c50ec0846ad297efe08c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
