# microsoft/SoftTeacher

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/SoftTeacher](https://github.com/microsoft/SoftTeacher)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/SoftTeacher/blob/main/README.md)
- README blob SHA: da2fc59276695e159947245c5c6add9c6fa8944e
- README bytes captured: 10956
- README truncated at capture limit: False
- Repository ID: 393375313
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Semi-Supervised Learning, Object Detection, ICCV2021

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:59:00+00:00

### Short excerpt (up to 300 words)

> make install Ubuntu 16.04 Anaconda3 with

### README headings

- End-to-End Semi-Supervised Object Detection with Soft Teacher
- Citation
- Main Results
- Partial Labeled Data
- 1% labeled data
- 5% labeled data
- 10% labeled data
- Full Labeled Data
- Faster R-CNN (ResNet-50)
- Faster R-CNN (ResNet-101)
- Notes
- Usage
- Requirements
- Notes
- Installation
- Data Preparation
- YOUR_DATA should be a directory contains coco dataset.
- For eg.:
- YOUR_DATA/
- coco/
- train2017/
- val2017/
- unlabeled2017/
- annotations/
- Training
- JOB_TYPE: 'baseline' or 'semi', decide which kind of job to run
- PERCENT_LABELED_DATA: 1, 5, 10. The ratio of labeled coco data in whole training dataset.
- GPU_NUM: number of gpus to run the job
- Evaluation
- Inference

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> make install

### Technology and requirements: Requirements

> Ubuntu 16.04 Anaconda3 with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 178,417 |
| Shell | 2,800 |
| Makefile | 354 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: mmcv-full, prettytable, torch, torchvision, wandb
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 928
- Forks at capture: 126
- Last updated: 2026-11-19T22:17:57Z
- Last pushed: 2024-06-09T18:02:12Z
- Topics: iccv2021, object-detection, semi-supervised-learning

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/SoftTeacher)
- [README](https://github.com/microsoft/SoftTeacher/blob/main/README.md)
- [Issues](https://github.com/microsoft/SoftTeacher/issues)
- [Releases](https://github.com/microsoft/SoftTeacher/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
