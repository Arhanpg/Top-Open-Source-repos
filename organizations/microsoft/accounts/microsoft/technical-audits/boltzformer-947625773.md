# microsoft/BoltzFormer

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/BoltzFormer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:20:59+00:00

## Project purpose

Theodore Zhao*, Sid Kiblawi*, Naoto Usuyama, Ho Hin Lee, Sam Preston, Hoifung Poon, Mu Wei‡

## Why this project is used

Boltzmann Attention Sampling for Image Analysis with Small Objects

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Cuda, C++, Jupyter Notebook, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: deepspeed, hydra-core, kornia, lightning, ninja, numpy, open-clip-torch, opencv-python, packaging, pandas, python-dotenv, scikit-learn, sentencepiece, setuptools, timm, torch, torchaudio, torchvision, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modeling/pixel_decoder/ops/src/cpu/ms_deform_attn_cpu.cpp, modeling/pixel_decoder/ops/src/cpu/ms_deform_attn_cpu.h, modeling/pixel_decoder/ops/src/cuda/ms_deform_attn_cuda.h, modeling/pixel_decoder/ops/src/ms_deform_attn.h

## Setup and usage

- Installation: git clone https://github.com/microsoft/BoltzFormer.git
- Example Usage: We provide the basic model forward pass usage below. We will release the associated training and evaluation framework soon.
- Example Usage: from PIL import Image
- Example Usage: from hydra import compose
- Example Usage: from hydra.core.global_hydra import GlobalHydra

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/BoltzFormer/blob/main/README.md
- README SHA: 426ac00f32d356b56011c9ca3154dcdfb18df3cc
- Manifests: assets/requirements.txt, modeling/pixel_decoder/ops/setup.py
- Sampled source files: modeling/pixel_decoder/ops/src/cpu/ms_deform_attn_cpu.cpp, modeling/pixel_decoder/ops/src/cpu/ms_deform_attn_cpu.h, modeling/pixel_decoder/ops/src/cuda/ms_deform_attn_cuda.h, modeling/pixel_decoder/ops/src/ms_deform_attn.h
- Git tree state: captured
- Evidence fingerprint: 60218a26671c89acd5bebaf3d7bb1cf80c5251acdffc5bb9ac3f3be43ad409ac

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
