# amazon-science/progressive-coordinate-transforms

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/progressive-coordinate-transforms
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:17:19+00:00

## Project purpose

This repository is the official implementation of PCT.

## Why this project is used

Progressive Coordinate Transforms for Monocular 3D Object Detection, NeurIPS 2021

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: opencv-python, pyyaml, scipy, tqdm
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/backbones/modeling_resnet.py, lib/backbones/plainnet.py, lib/backbones/pointnet.py, lib/backbones/resnet.py

## Setup and usage

- Installation: Download this repository (tested under python3.7, pytorch1.3.1 and ubuntu 16.04.7). There are also some dependencies like cv2, yaml, tqdm, etc., and please install them accordingly:
- Installation: pip install -r requirements
- Installation: Then, you need to compile the evaluation script:
- Installation: cd root/tools/kitti_eval

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/progressive-coordinate-transforms/blob/main/README.md
- README SHA: 873b6ceb10d2cd062ae135ff5fa520225ef63ad6
- Manifests: requirements.txt
- Sampled source files: lib/backbones/modeling_resnet.py, lib/backbones/plainnet.py, lib/backbones/pointnet.py, lib/backbones/resnet.py
- Git tree state: captured
- Evidence fingerprint: 799b677710245515080f6c1297f2a6ad2979ed2c09ddcead7ccbbafcc970c43c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
