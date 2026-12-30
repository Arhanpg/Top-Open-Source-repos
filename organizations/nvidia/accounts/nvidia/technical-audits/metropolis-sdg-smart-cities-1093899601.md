# NVIDIA/metropolis-sdg-smart-cities

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/metropolis-sdg-smart-cities
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:13:03+00:00

## Project purpose

An end-to-end workflow for generating photo-realistic synthetic data for Vision-Language Models (VLMs) training on traffic scenarios. The pipeline simulates scenes in CARLA, extracts rich ground truth, applies COSMOS photo-realistic augmentation, and performs SoM-aligned post-processing.

## Why this project is used

Metropolis Smart-City Synthetic Data Generation Recipe allows you to generate synthetic data and then augment them. The generated data then can be used to fine-tune VLM models such as Cosmos Reason (CR).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, PowerShell, Shell, Jupyter Notebook, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aiohttp, carla, colorama, gradio-client, jupyterlab, matplotlib, notebook, numpy, openai, opencv-python, pyyaml, requests, toml
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modules/augmentation/modules/cli.py, modules/carla-ground-truth-generation/main.py, deploy/compose/deploy.sh, modules/augmentation/modules/cosmos_execution/gradio.py

## Setup and usage

- Quickstart (Docker Compose): 1) Clone the repository
- Quickstart (Docker Compose): git clone https://github.com/NVIDIA/metropolis-sdg-smart-cities.git
- Quickstart (Docker Compose): cd metropolis-sdg-smart-cities
- Quickstart (Docker Compose): 2) Download sample CARLA logs
- Quickstart (Docker Compose): > **Note:** Sample logs are provided by Inverted AI. Please review the data terms of use to determine whether they are appropriate for your purposes. If you have your own data you may skip this step and place it under ./data/examples/
- Quickstart (Docker Compose): git clone https://github.com/inverted-ai/metropolis.git
- Quickstart (Docker Compose): mv ./metropolis/examples ./data/examples
- Quickstart (Docker Compose): 3) Set up the deployment configuration. You need to provide your NGC_API_KEY with access to pull images from build.nvidia and Hugging Face Token with access to the checkpoints mentioned under Prerequisites. The other parameters are optional to configure GPU IDs that each NIM/service should run on, and ports to launch the NIMs on. By default, they a

## Limitations and caveats

- Security and Compliance: - Never commit secrets. Use deploy/compose/env.example as a template and keep your real env out of version control
- Security and Compliance: - Review third-party licenses used by COSMOS, NIM images, and CARLA
- Security and Compliance: - Production deployments should add logging/monitoring, authN/authZ, and secret rotation

## Evidence and provenance

- README: https://github.com/NVIDIA/metropolis-sdg-smart-cities/blob/main/README.md
- README SHA: 914851093b5ce17d3c301200ebd3a8ae48f3b104
- Manifests: pyproject.toml, modules/pyproject.toml, modules/augmentation/pyproject.toml, modules/carla-ground-truth-generation/pyproject.toml, modules/carla-ground-truth-generation/requirements.txt
- Sampled source files: modules/augmentation/modules/cli.py, modules/carla-ground-truth-generation/main.py, deploy/compose/deploy.sh, modules/augmentation/modules/cosmos_execution/gradio.py
- Git tree state: captured
- Evidence fingerprint: 11a4f1e2cfa4aa0647bdff70c3373c9a6d85b01f080902bbda3fe9cbf868a86a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
