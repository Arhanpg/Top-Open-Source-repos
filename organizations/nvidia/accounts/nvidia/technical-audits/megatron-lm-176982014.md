# NVIDIA/Megatron-LM

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Megatron-LM
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:49:04+00:00

## Project purpose

Megatron-LM and Megatron Core =============================

## Why this project is used

Framework for distributed pre-training and post-training of generative AI models.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Standard ML, C++, Cuda, MDX, Jinja, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: av, datasets, einops, emerging_optimizers, fastapi, flashinfer-python, megatron-energon, multi-storage-client, numpy, nvidia-resiliency-ext, onnxscript, opentelemetry-api, packaging, tensorstore, torch, tqdm, wget, zstandard
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: megatron/core/tuning/__main__.py, megatron/inference/integrations/dynamo/__main__.py, megatron/inference/integrations/dynamo/main.py, megatron/core/__init__.py

## Setup and usage

- Getting Started: **Compatibility:** Python **3.12+** and PyTorch **2.6.0+** recommended. For source development, the tested NGC PyTorch base images are pinned in docker/.ngc_version.dev and docker/.ngc_version.lts.
- Getting Started: **Install from PyPI:**
- Getting Started: uv pip install megatron-core
- Getting Started: **Or clone and install from source:**
- Getting Started: git clone https://github.com/NVIDIA/Megatron-LM.git
- Getting Started: > **Note:** Building from source can use a lot of memory. If the build runs out of memory, limit parallel compilation jobs by setting MAX_JOBS (for example, MAX_JOBS=4 uv pip install -e .).
- Getting Started: For NVIDIA GPU Cloud (NGC) container setup and all installation options, review the **Installation Guide**.
- Getting Started: - **Your First Training Run** - End-to-end training examples with data preparation

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/Megatron-LM/blob/main/README.md
- README SHA: 20678c8d9619e4d8294d94feb307d64a2047553e
- Manifests: pyproject.toml, setup.py, docker/lts/requirements.txt, examples/mamba/Dockerfile, examples/multimodal/Dockerfile, megatron/core/requirements.txt
- Sampled source files: megatron/core/tuning/__main__.py, megatron/inference/integrations/dynamo/__main__.py, megatron/inference/integrations/dynamo/main.py, megatron/core/__init__.py
- Git tree state: captured
- Evidence fingerprint: b6df4f459567b42b1b77f4cdd3c53172b6ccb8d3770409951160eb684134d96d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
