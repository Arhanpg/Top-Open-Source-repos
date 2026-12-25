# amazon-science/unified-ept

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/unified-ept
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:17:44+00:00

## Project purpose

Code for the ICCV 2021 Workshop paper: A Unified Efficient Pyramid Transformer for Semantic Segmentation.

## Why this project is used

A Unified Efficient Pyramid Transformer for Semantic Segmentation, ICCVW 2021

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Cuda, C++
- Frameworks/libraries: Unknown / not established
- Dependency names: mmcv, mmsegmentation, timm
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: models/ops/src/cuda/ms_deform_attn_cuda.h, models/ops/src/ms_deform_attn.h, models/ops/src/vision.cpp, builder.py

## Setup and usage

- Installation: * Linux, CUDA>=10.0, GCC>=5.4
- Installation: * Create a conda environment:
- Installation: conda create -n unept python=3.7 pip
- Installation: Then, activate the environment:
- Installation: * PyTorch>=1.5.1, torchvision>=0.6.1 (following instructions here)
- Installation: conda install pytorch==1.5.1 torchvision==0.6.1 cudatoolkit=10.2 -c pytorch
- Installation: * Install MMCV, MMSegmentation, timm
- Installation: pip install -r requirements.txt

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/unified-ept/blob/main/README.md
- README SHA: a8b43015af486f8284aff9930d5167c0d1d86e5c
- Manifests: requirements.txt
- Sampled source files: models/ops/src/cuda/ms_deform_attn_cuda.h, models/ops/src/ms_deform_attn.h, models/ops/src/vision.cpp, builder.py
- Git tree state: captured
- Evidence fingerprint: b377937e031ec4c02a2d3f256506e0f9216ad39aabda086a6ca38e60c532b4ca

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
