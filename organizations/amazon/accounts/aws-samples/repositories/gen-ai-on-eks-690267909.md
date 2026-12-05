# aws-samples/gen-ai-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/gen-ai-on-eks](https://github.com/aws-samples/gen-ai-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/gen-ai-on-eks/blob/main/README.md)
- README blob SHA: 68438406a1adec96135289f6c95976839b63ed93
- README bytes captured: 4550
- README truncated at capture limit: False
- Repository ID: 690267909
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository aims to showcase how to finetune a FM model in Amazon EKS cluster using, JupyterHub to provision notebooks and craft both serving and training scripts, RayOperator to manage Ray Clusters and Karpenter to manage Node Scaling.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T11:15:13+00:00

### Short excerpt (up to 300 words)

> AWS Credentials configured AWS See CONTRIBUTING for more

### README headings

- Fine-tuning Foundation Models on Amazon EKS for AI/ML Workloads
- Prerequisites
- Create Spot Instance Linked Role
- High Level Architecture
- Environment Setup
- Apply Terraform Script
- Exporting terraform outputs
- Update Kubeconfig
- Validate Cluster Setup
- Modules in This Demonstration
- Demonstration Flow Diagram
- [1. Experimenting and creating our Serving and Training scripts for fine-tuning purposes in a Jupyter Notebook](./modules/1-crafting-serving-training-notebook.md)
- [2. Creating all the artifacts needed to define a pipeline for fine-tuning in a Jupyter Notebook](./modules/1.2-creating-artifacts-fine-tunning-pipeline.md)
- [2. Serving finetuned model with contextual data using RayOperator](./modules/2-serving-finetuned-model.md)
- Security
- License
- Tear down

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> AWS Credentials configured AWS

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 164,837 |
| HCL | 23,929 |
| Python | 22,247 |
| Shell | 9,511 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- sample_app/requirements.txt (capture: captured) — dependency clues: Jinja2, MarkupSafe, Pillow, PyYAML, aiofiles, altair, annotated-types, anyio, attrs, certifi, charset-normalizer, click, contourpy, cycler, fastapi, ffmpy, filelock, fonttools, fsspec, gradio

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 53
- Forks at capture: 24
- Last updated: 2026-05-12T07:56:03Z
- Last pushed: 2025-06-17T19:16:18Z
- Topics: amazon-eks, eks, gen-ai, karpenter, kubernetes

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/gen-ai-on-eks)
- [README](https://github.com/aws-samples/gen-ai-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/gen-ai-on-eks/issues)
- [Releases](https://github.com/aws-samples/gen-ai-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
