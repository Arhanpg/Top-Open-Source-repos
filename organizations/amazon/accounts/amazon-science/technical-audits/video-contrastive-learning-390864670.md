# amazon-science/video-contrastive-learning

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/video-contrastive-learning
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:27:57+00:00

## Project purpose

This is the official PyTorch implementation of our VCLR paper.

## Why this project is used

Video Contrastive Learning with Global Context, ICCVW 2021

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: dataset/__init__.py, dataset/dataset_builder.py, dataset/dataset_downstream.py, dataset/dataset_kinetics.py

## Setup and usage

- Installation: - Step1: Install mmaction2
- Installation: To make sure the results can be reproduced, please use our forked version of mmaction2 (version: 0.11.0):
- Installation: git clone https://github.com/KuangHaofei/mmaction2
- Installation: - Step2: Prepare the pretrained weights
- Installation: Our pretrained backbone have different format with the backbone of mmaction2, it should be transferred to mmaction2 format. We provide the transferred version of our K400 pretrained weights, TSN and TSM. We also provide the script for transferring weights, you can find it here.
- Installation: Moving the pretrained weights to checkpoints directory:
- Installation: wget https://haofeik-data.s3.amazonaws.com/VCLR/pretrained/vclr_mm.pth
- Installation: wget https://haofeik-data.s3.amazonaws.com/VCLR/pretrained/vclr_mm_tsm.pth

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/video-contrastive-learning/blob/main/README.md
- README SHA: 643830564a134dcf1c80174b8555c1ccde0d4746
- Manifests: none
- Sampled source files: dataset/__init__.py, dataset/dataset_builder.py, dataset/dataset_downstream.py, dataset/dataset_kinetics.py
- Git tree state: captured
- Evidence fingerprint: 5b2f16d7bdaa543b1eaa09d6f1a94926b3df921bba19b660f4625da0ce6667a0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
