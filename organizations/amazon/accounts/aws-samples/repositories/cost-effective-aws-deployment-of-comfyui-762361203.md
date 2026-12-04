# aws-samples/cost-effective-aws-deployment-of-comfyui

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cost-effective-aws-deployment-of-comfyui](https://github.com/aws-samples/cost-effective-aws-deployment-of-comfyui)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cost-effective-aws-deployment-of-comfyui/blob/main/README.md)
- README blob SHA: 24c9c6390036acb13c211f177d5673a1dd8ed91d
- README bytes captured: 27613
- README truncated at capture limit: False
- Repository ID: 762361203
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Cost effective solution to deploy ComfyUI on AWS with simple deployment process using ECS and CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T12:29:28+00:00

### Short excerpt (up to 300 words)

> English | 日本語 | 1. **Effortless Deployment** 🚀: Dockerfile includes only ComfyUI **No EBS backup automation**

### README headings

- ComfyUI on AWS
- Solution Features
- Architecture Overview
- Services
- Getting Started
- Prepare the AWS environment
- Deploying ComfyUI
- Option B: Local deployment (requires Docker or Finch)
- Verifying the Deployment
- Uploading models
- 1. SSM into EC2
- 2. SSH into Container
- 3. install models, loras, controlnets or whatever you need (you can also include all in a script and execute it to install)
- FACE SWAP EXAMPLE Upscaler - https://huggingface.co/ai-forever/Real-ESRGAN
- Access ComfyUI
- User Guide
- Deploy Option
- Delete deployments and cleanup resources
- Notes and Additional Information
- Cost Estimation
- Flexible Workload (Default)
- Business-Critical Workload
- Useful Commands
- Auto-Scaling Behavior
- Known Limitations
- Configuration Reference
- Well-Architected Considerations
- IAM Roles and Permissions
- Q&A
- Does the Dockerfile already pre-install models?

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> English | 日本語 |

### Features and capabilities: Solution Features

> 1. **Effortless Deployment** 🚀:

### Getting started and usage: Does the Dockerfile already pre-install models?

> Dockerfile includes only ComfyUI

### Limitations and security: Known Limitations

> **No EBS backup automation**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 106,095 |
| Shell | 9,744 |
| Dockerfile | 1,865 |
| Makefile | 1,573 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: aws-cdk
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto, cdk-nag, constructs, pytest, syrupy
- comfyui_aws_stack/docker/Dockerfile (capture: captured)
- comfyui_aws_stack/lambda/cert_lambda/requirements.txt (capture: captured) — dependency clues: pyOpenSSL

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 127
- Forks at capture: 39
- Last updated: 2026-11-03T17:11:32Z
- Last pushed: 2026-08-10T08:57:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cost-effective-aws-deployment-of-comfyui)
- [README](https://github.com/aws-samples/cost-effective-aws-deployment-of-comfyui/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cost-effective-aws-deployment-of-comfyui/issues)
- [Releases](https://github.com/aws-samples/cost-effective-aws-deployment-of-comfyui/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
