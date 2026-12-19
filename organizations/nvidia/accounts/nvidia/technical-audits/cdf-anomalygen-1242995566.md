# NVIDIA/cdf-anomalygen

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cdf-anomalygen
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:15:57+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2026 NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0

## Why this project is used

Diffusion-based pipeline for generating photorealistic, mask-aligned synthetic anomaly images for industrial visual inspection from only a few real examples

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, HTML, Shell, Dockerfile, Standard ML
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, attrs, better-profanity, boto3, cattrs, datasets, diffusers, einops, flask, flask-cors, ftfy, fvcore, httpx, huggingface-hub, hydra-core, imageio, jaraco.context, jsonschema, loguru, matplotlib, megatron-core, msgpack, multi-storage-client, nvidia-cudnn-frontend, nvidia-ml-py, obstore, omegaconf, onnxscript, opencv-python-headless, pandas, peft, pillow, protobuf, pycocotools, pydantic, pytz, pyyaml, qwen-vl-utils, requests, retinaface-py, safetensors, scikit-image, scikit-learn, scipy, sentencepiece, setuptools, termcolor, threadpoolctl, timm, tqdm, transformers, tyro, urllib3, wandb, webdataset, wheel
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: anomalygen/auto_mask_placement/gui/backend/app.py, ag_config/__init__.py, ag_config/exp_texture_ft_phone_screen.py, ag_config/exp_texture_ft_phone_screen_legacy.py

## Setup and usage

- Installation: - NVIDIA driver supporting CUDA 13.2, and a **visible GPU at build time** — some of the compiled
- Installation: CUDA extensions autodetect the target arch, and silently build without GPU kernels if they cannot
- Installation: - A host C/C++ toolchain (gcc/g++) and git — several dependencies are compiled from source
- Installation: or installed straight from a git URL.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cdf-anomalygen/blob/main/README.md
- README SHA: 4cfa3cc48e0b87414b90525cbe1ab90758bf7d5f
- Manifests: pyproject.toml, requirements.txt, docker/Dockerfile, assets/lerobot_stub/pyproject.toml, assets/nltk_stub/pyproject.toml, assets/pycountry_stub/pyproject.toml
- Sampled source files: anomalygen/auto_mask_placement/gui/backend/app.py, ag_config/__init__.py, ag_config/exp_texture_ft_phone_screen.py, ag_config/exp_texture_ft_phone_screen_legacy.py
- Git tree state: captured
- Evidence fingerprint: b06af4d8a1261cf780903d2f96107370418042c6dd45f35cdf0bea84c0c7c551

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
