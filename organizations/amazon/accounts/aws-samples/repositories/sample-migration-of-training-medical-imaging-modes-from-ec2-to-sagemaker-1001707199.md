# aws-samples/sample-migration-of-training-medical-imaging-modes-from-ec2-to-sagemaker

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-migration-of-training-medical-imaging-modes-from-ec2-to-sagemaker](https://github.com/aws-samples/sample-migration-of-training-medical-imaging-modes-from-ec2-to-sagemaker)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-migration-of-training-medical-imaging-modes-from-ec2-to-sagemaker/blob/main/README.md)
- README blob SHA: 0769b2128efcc04c692b83d18a1bc0269d722993
- README bytes captured: 10565
- README truncated at capture limit: False
- Repository ID: 1001707199
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:37:16+00:00

### Short excerpt (up to 300 words)

> This repository contains two make install AWS account with SageMaker

### README headings

- Migrating Medical Imaging Training from EC2 to Amazon SageMaker
- Overview
- Repository Structure
- Prerequisites
- Quick Start
- 1. Clone and configure
- Create your private config (gitignored)
- 2. Verify your AWS setup
- 3. Run notebooks or use the CLI
- Run a single notebook
- Run all segmentation notebooks
- Run all classification notebooks
- Running Notebooks
- Preview what substitutions will be applied
- Run a single notebook (output saved to ./notebook_outputs/)
- Run all notebooks
- Run only segmentation or classification
- Skip specific notebooks
- Stop on first failure
- CLI Runner (`run.py`)
- Segmentation
- Classification
- Workshop 1: Medical Image Classification
- Workshop 2: Medical Image Segmentation
- Testing
- Install test dependencies
- Quick validation (no AWS resources created)
- Full integration (creates real resources — costs money)
- Cost Optimization
- Troubleshooting

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository contains two

### Getting started and usage: Install test dependencies

> make install

### Technology and requirements: Prerequisites

> AWS account with SageMaker

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 324,187 |
| Jupyter Notebook | 175,175 |
| Makefile | 5,298 |
| Shell | 5,002 |
| Dockerfile | 962 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- tests/requirements.txt (capture: captured) — dependency clues: boto3, ipykernel, moto, nbclient, nbformat, papermill, pytest, pytest-ordering, pytest-timeout, sagemaker
- medical-image-segmentation/notebooks/requirements.txt (capture: captured) — dependency clues: SimpleITK, einops, mlflow, monai, natsort, nibabel, numpy, sagemaker, tensorboard, torch, tqdm, wandb
- medical-image-classification/notebooks/00_ec2_training/requirements.txt (capture: captured) — dependency clues: einops, ipykernel, itk, monai, numpy, protobuf, tensorboard, torch, torchvision, tqdm
- medical-image-classification/notebooks/01_data_preprocessing/Dockerfile (capture: captured)
- medical-image-classification/notebooks/02_sm_script_mode/requirements.txt (capture: captured) — dependency clues: itk, monai, nibabel, simpleitk, smdebug, torch, torchvision

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 17
- Forks at capture: 8
- Last updated: 2026-10-27T18:34:17Z
- Last pushed: 2026-09-01T02:12:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-migration-of-training-medical-imaging-modes-from-ec2-to-sagemaker)
- [README](https://github.com/aws-samples/sample-migration-of-training-medical-imaging-modes-from-ec2-to-sagemaker/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-migration-of-training-medical-imaging-modes-from-ec2-to-sagemaker/issues)
- [Releases](https://github.com/aws-samples/sample-migration-of-training-medical-imaging-modes-from-ec2-to-sagemaker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
