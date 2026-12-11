# aws-samples/sample-synthetic-data-augmentation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-synthetic-data-augmentation](https://github.com/aws-samples/sample-synthetic-data-augmentation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-synthetic-data-augmentation/blob/main/README.md)
- README blob SHA: 6a70b9f430b2e14e5bc5523812853092ee781b4a
- README bytes captured: 24152
- README truncated at capture limit: False
- Repository ID: 1341308834
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:43:22+00:00

### Short excerpt (up to 300 words)

> This project explores using From the repository root, Before you start, you'll See CONTRIBUTING for more

### README headings

- Synthetic Data Augmentation
- Overview
- Prerequisites
- Project Structure
- Classes
- Installation
- Configuration
- Usage
- 1. Download OpenImages Data
- Prerequisites: Create an S3 Bucket
- Create a bucket (name must be globally unique)
- Verify it was created
- Download Images
- Download to S3
- 2. Stage Annotation CSVs
- 3. Create YOLO Dataset
- 4. Generate Synthetic Data
- 5. Train YOLO Model
- Baseline training (original images only) — from the step-3 prefix
- Training with synthetic augmentation — from the step-4 --dataset-prefix,
- using the data.yaml that step 4 generated there
- Setting Up a SageMaker AI Execution Role
- Create the trust policy file
- Create the role
- Scoped execution-role policy: only what the workload uses.
- Attach the scoped policy inline (no AmazonSageMakerFullAccess / AmazonS3FullAccess)
- Get the role ARN
- 6. Evaluate
- Download the held-out test set and write val_dataset.yaml
- Run validation for BOTH trained models (compare_results.py needs both outputs)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project explores using

### Getting started and usage: Installation

> From the repository root,

### Technology and requirements: Prerequisites

> Before you start, you'll

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 117,797 |
| Jupyter Notebook | 6,915 |
| Shell | 1,840 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: accelerate, boto3, click, diffusers, kernels, matplotlib, numpy, opencv-python, pandas, pillow, polars, pyyaml, requests, s3fs, sagemaker, torch, tqdm, transformers, ultralytics
- qwen_image_edit/requirements.txt (capture: captured) — dependency clues: Pillow, accelerate, boto3, kernels, numpy, polars, s3fs, tqdm, transformers
- scripts/pyproject.toml (capture: captured) — dependency clues: Pillow, accelerate, boto3, diffusers, ipykernel, kernels, numpy, polars, s3fs, torch, torchaudio, torchvision, tqdm, transformers
- yolo_training/requirements.txt (capture: captured) — dependency clues: pyyaml, ultralytics

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-20T09:27:13Z
- Last pushed: 2026-11-24T02:11:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-synthetic-data-augmentation)
- [README](https://github.com/aws-samples/sample-synthetic-data-augmentation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-synthetic-data-augmentation/issues)
- [Releases](https://github.com/aws-samples/sample-synthetic-data-augmentation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
