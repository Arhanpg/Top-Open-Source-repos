# microsoft/ASL-STEM-Wiki

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ASL-STEM-Wiki
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:10:46+00:00

## Project purpose

This repository contains the code supporting our paper titled "ASL STEM Wiki: Dataset and Benchmark for Interpreting STEM Articles". Specifically, it contains code for replicating our fingerspelling detection and alignment benchmarks. Below, you will find instructions on how to use the code.

## Why this project is used

Code for the ASL STEM Wiki baselines

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, fire, hydra-core, matplotlib, mediapipe, numpy, opencv-python, pandas, scipy, torch, tqdm, transformers, wandb
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/align.py, src/datasets.py, src/metrics.py

## Setup and usage

- Getting started: Install dependencies:
- Getting started: pip install -r requirements.txt
- Getting started: wget https://download.microsoft.com/download/4/c/f/4cfec788-7478-4e47-9a15-ace9b6a96198/ASL_STEM_Wiki.zip
- Getting started: unzip ASL_STEM_Wiki.zip ASL_STEM_Wiki_data
- Getting started: Preprocess data (note - this may take a while):
- Getting started: python src/run_mediapipe.py
- Usage: **Train fingerspelling detection model**
- Usage: Setup configs in src/train.py:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ASL-STEM-Wiki/blob/main/README.md
- README SHA: a32f3dfe9fc1002b5ec633b95900c928afbc4698
- Manifests: requirements.txt
- Sampled source files: src/main.py, src/align.py, src/datasets.py, src/metrics.py
- Git tree state: captured
- Evidence fingerprint: 0a8ec69de6817f85870574c1ad28ca545770fc26c265d514e054387b5b40b2c7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
