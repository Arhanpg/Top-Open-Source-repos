# SAP-samples/explaining-sparse-autoencoder-latents-with-domain-adapted-llms

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/explaining-sparse-autoencoder-latents-with-domain-adapted-llms
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:23:05+00:00

## Project purpose

This repository contains the code and experimental results for our work on **explaining sparse autoencoder (SAE) latents using domain-adapted large language models**.

## Why this project is used

"Explaining Sparse Autoencoder Latents With Domain Adapted LLMS" aims to investigate how to best explain features of an LLM.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, JavaScript, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, datasets, flask, generative-ai-hub-sdk, huggingface-hub, matplotlib, numpy, pandas, python-dotenv, requests, safetensors, scikit-learn, scipy, sentencepiece, torch, tqdm, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Interpretability-App/viewer/app.py, Interpretability-App/pipeline/run_manager.py, Interpretability-App/scripts/00_generate_dataset/generate_dataset.py, Interpretability-App/scripts/01_collect_activations/collect_activations.py

## Setup and usage

- Download and Installation: git clone https://github.com/SAP-samples/explaining-sparse-autoencoder-latents-with-domain-adapted-llms.git
- Download and Installation: cd explaining-sparse-autoencoder-latents-with-domain-adapted-llms

## Limitations and caveats

- Known Issues: - The pipeline scripts under Paper-Code/ contain absolute cluster paths, SLURM
- Known Issues: directives, and internal model checkpoint names from the original research environment. They are
- Known Issues: provided for transparency and reproducibility and are expected to be adapted before use elsewhere.
- Known Issues: - Some result files under Paper-Results/ are large (up to ~64 MB).

## Evidence and provenance

- README: https://github.com/SAP-samples/explaining-sparse-autoencoder-latents-with-domain-adapted-llms/blob/main/README.md
- README SHA: e372fe43cf39afb8a761b362ccc0768d9bb82875
- Manifests: Interpretability-App/requirements.txt
- Sampled source files: Interpretability-App/viewer/app.py, Interpretability-App/pipeline/run_manager.py, Interpretability-App/scripts/00_generate_dataset/generate_dataset.py, Interpretability-App/scripts/01_collect_activations/collect_activations.py
- Git tree state: captured
- Evidence fingerprint: 9d4b712ae4f81bc8625e37d73024807fe8999b83a7da19bd0a7be8e36091806b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
