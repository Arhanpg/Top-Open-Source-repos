# aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda](https://github.com/aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda/blob/main/README.md)
- README blob SHA: 47b48725af6c2bc74d0da8e689d4044a36aef951
- README bytes captured: 15931
- README truncated at capture limit: False
- Repository ID: 1381130067
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:09:14+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda.git cd The CDK stack builds Third-party binaries are **not** **Memory is hard-isolated. Compute

### README headings

- GPU Sharing and Autoscaling on Amazon EKS with HAMi, KEDA and Karpenter
- Table of contents
- Architecture
- What makes this non-obvious
- Prerequisites
- Quick start
- 1. Python env for CDK (must be 3.10+)
- 2. Fetch the third-party Helm charts (not vendored — Apache-2.0 upstream)
- 3. Stage 1 — VPC, EKS cluster, ECR repositories (charts disabled)
- 4. Mirror all container images into ECR (~5 GB, one time)
- 5. Stage 2 — install HAMi, Karpenter and KEDA
- 6. Connect to the private cluster (leave running in its own terminal)
- then, in another terminal:
- 7. Render manifests with your account's values
- Walkthrough 1 — four workloads on one GPU
- submit four real PyTorch training jobs
- GPU=Tesla T4  visible_mem=3800MiB       <- not 15360
- Walkthrough 2 — autoscaling the GPU fleet
- Repository layout
- Configuration
- Cleanup
- remove demo workloads first
- then destroy the stack
- Limitations and trade-offs
- Troubleshooting
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> git clone https://github.com/aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda.git cd

### Architecture and design: Architecture

> The CDK stack builds

### Technology and requirements: Prerequisites

> Third-party binaries are **not**

### Limitations and security: Limitations and trade-offs

> **Memory is hard-isolated. Compute

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 49,670 |
| Shell | 15,654 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.lambda-layer-kubectl-v36, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-18T02:56:49Z
- Last pushed: 2026-09-22T08:42:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda)
- [README](https://github.com/aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda/issues)
- [Releases](https://github.com/aws-samples/sample-gpu-management-eks-with-hami-karpenter-keda/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
