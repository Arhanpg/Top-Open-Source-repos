# amazon-science/Spherical_Diffusion_Policy

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/Spherical_Diffusion_Policy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T08:07:05+00:00

## Project purpose

By Xupeng Zhu, Fan Wang, Robin Walters, and [Jane Shi]()

## Why this project is used

[ICML 2025] Official implementation of Spherical Diffusion Policy: A SE(3) Equivariant Visuomotor Policy with Spherical Fourier Representation

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, boto3, cffi, click, diffusers, dill, e3nn, einops, escnn, h5py, hydra-core, imagecodecs, imageio, imageio-ffmpeg, matplotlib, numba, numcodecs, numpy, opencv-python, psutil, pymunk, scikit-image, scipy, shapely, tensorboard, tensorboardX, termcolor, threadpoolctl, torch, torchaudio, torchvision, tqdm, wandb, zarr
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sdp/model/detr/main.py, eval.py, metric.py, scripts/_train_sdp_ablation.sh

## Setup and usage

- Step1: Installation: 1. Install the following apt packages for mujoco:
- Step1: Installation: sudo apt install -y libosmesa6-dev libgl1-mesa-glx libglfw3 patchelf
- Step1: Installation: 1. Install gfortran (dependency for escnn)
- Step1: Installation: sudo apt install -y gfortran
- Step1: Installation: 1. Install Mambaforge (recommended) or Anaconda
- Step1: Installation: git clone https://github.com/amazon-science/Spherical_Diffusion_Policy.git
- Step1: Installation: 1. Install environment:
- Step1: Installation: mamba env create -f conda_environment.yaml

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/Spherical_Diffusion_Policy/blob/main/README.md
- README SHA: 0f0354813dec401ab3b3af29ced3d6684cecea68
- Manifests: requirements.txt, setup.py, sdp/model/detr/setup.py
- Sampled source files: sdp/model/detr/main.py, eval.py, metric.py, scripts/_train_sdp_ablation.sh
- Git tree state: captured
- Evidence fingerprint: e890ca2a3b1725c520d4e32c8d9397e3bf147e2856c805de81978f2b4f935f6b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
