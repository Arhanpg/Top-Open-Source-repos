# Tencent/MedicalNet

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/MedicalNet
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:00:01+00:00

## Project purpose

This repository contains a Pytorch implementation of Med3D: Transfer Learning for 3D Medical Image Analysis. Many studies have shown that the performance on deep learning is significantly affected by volume of training data. The MedicalNet project aggregated the dataset with diverse modalities, target organs, and pathologies to to build relatively large datasets. Based on this dataset, a series of 3D-ResNet pre-trained models and corresponding transfer-learning training code are provided.

## Why this project is used

Many studies have shown that the performance on deep learning is significantly affected by volume of training data. The MedicalNet project provides a series of 3D-ResNet pre-trained models and relative code.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: argparse, nibabel, numpy, pip, scipy, torch
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: datasets/brains18.py, model.py, models/resnet.py, setting.py

## Setup and usage

- Installation: - Install Python 3.7.0
- Installation: - pip install -r requirements.txt

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/MedicalNet/blob/master/README.md
- README SHA: d02ea022cd4f8504097a2ceb3051959d56fbc6e5
- Manifests: requirements.txt
- Sampled source files: datasets/brains18.py, model.py, models/resnet.py, setting.py
- Git tree state: captured
- Evidence fingerprint: 2f19228344b5b6092bf296f0eb743fb3eb7d556ab7b7a1c1b75e528d1c6dfbdc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
