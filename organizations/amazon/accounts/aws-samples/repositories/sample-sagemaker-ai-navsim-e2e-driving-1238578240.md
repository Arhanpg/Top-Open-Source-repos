# aws-samples/sample-sagemaker-ai-navsim-e2e-driving

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sagemaker-ai-navsim-e2e-driving](https://github.com/aws-samples/sample-sagemaker-ai-navsim-e2e-driving)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sagemaker-ai-navsim-e2e-driving/blob/main/README.md)
- README blob SHA: 66d831056cb2c04c39e6c1008a7c227624d27333
- README bytes captured: 29815
- README truncated at capture limit: False
- Repository ID: 1238578240
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:41:37+00:00

### Short excerpt (up to 300 words)

> This project provides a Get started with 4 The ML Pipeline consists The following are required See CONTRIBUTING for more

### README headings

- SageMaker AI Pipeline for NAVSIM Autonomous Driving <!-- omit in toc -->
- Overview
- Architecture
- ML Pipeline Architecture
- Training Dataset
- NAVSIM Transfuser (container-navsim-transfuser)
- NAVSIM EgoStatusMLP (container-navsim-ego-mlp)
- PyTorch Sample Containers (container-pytorch-dlc / container-pytorch-dlc-byoc)
- Inference Architecture
- Development Environment Architecture
- Directory Structure
- Prerequisites
- Quick Start
- 1. Configure environment
- Edit .env to set your configuration (region, GitHub integration, etc.)
- 2. Deploy infrastructure (S3, ECR, Notebook, MLflow, etc.)
- 3. Open JupyterLab
- 4. Run pipeline (from JupyterLab terminal)
- Setup and Demos
- Cleanup
- Documentation
- Third-Party Licenses
- Third-Party Data Notice
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project provides a

### Getting started and usage: Quick Start

> Get started with 4

### Architecture and design: ML Pipeline Architecture

> The ML Pipeline consists

### Technology and requirements: Prerequisites

> The following are required

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 272,637 |
| Shell | 163,777 |
| Jupyter Notebook | 138,577 |
| Dockerfile | 4,272 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- demo-app/requirements.txt (capture: captured) — dependency clues: boto3, numpy, pandas, plotly, streamlit
- demo-carla/transfuser/requirements.txt (capture: captured) — dependency clues: boto3, carla, numpy, opencv-python, scipy, timm, torch, torchvision
- pipelines/container-navsim-ego-mlp/Dockerfile (capture: captured)
- pipelines/container-navsim-ego-mlp/requirements.txt (capture: captured) — dependency clues: boto3, matplotlib, mlflow, pandas, sagemaker-mlflow, scikit-learn
- pipelines/container-navsim-transfuser/Dockerfile (capture: captured)
- pipelines/container-navsim-transfuser/requirements.txt (capture: captured) — dependency clues: boto3, matplotlib, mlflow, opencv-python-headless, pandas, sagemaker-mlflow, scikit-learn, timm

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-05-31T13:52:33Z
- Last pushed: 2026-05-15T10:04:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sagemaker-ai-navsim-e2e-driving)
- [README](https://github.com/aws-samples/sample-sagemaker-ai-navsim-e2e-driving/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sagemaker-ai-navsim-e2e-driving/issues)
- [Releases](https://github.com/aws-samples/sample-sagemaker-ai-navsim-e2e-driving/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
