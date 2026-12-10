# aws-samples/sample-slemify

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-slemify](https://github.com/aws-samples/sample-slemify)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-slemify/blob/main/README.md)
- README blob SHA: 75b842accb10a1b7e4d9822fa322960dc497f94e
- README bytes captured: 23507
- README truncated at capture limit: False
- Repository ID: 1237849841
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Slemify demonstrates how to fine-tune and serve Small Language Models (1-8B parameters) on Kubernetes using CPUs. It takes a single YAML configuration, generates synthetic training data via an LLM API, fine-tunes a base model on a Spot GPU, quantizes it, and deploys it for inference on CPU nodes with autoscaling.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:39:13+00:00

### Short excerpt (up to 300 words)

> K8s Autoscaling Analyst. Tiered expert.yaml → [DATA] → EKS cluster with EKS

### README headings

- Slemify
- When to Use an SLM
- SLMs + LLMs Together
- How It Works
- Quick Start
- Prerequisites
- 1. Define your task
- 2. Upload your training data
- 3. Deploy
- 4. View the report
- How Much Data Do I Need?
- Cost
- Examples
- Deep Dives
- Architecture
- Commands
- FAQ
- Agent Skill
- References

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Examples

> K8s Autoscaling Analyst. Tiered

### Architecture and design: How It Works

> expert.yaml → [DATA] →

### Technology and requirements: Prerequisites

> EKS cluster with EKS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 389,922 |
| Python | 291,233 |
| Dockerfile | 5,515 |
| Makefile | 989 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ec2, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/eks, github.com/aws/aws-sdk-go-v2/service/iam, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/pricing, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/ssm
- src/Makefile (capture: captured)
- examples/k8s-autoscaling/demo/Dockerfile (capture: captured)
- examples/k8s-autoscaling/demo/Makefile (capture: captured)
- src/containers/classifier-serving/Dockerfile (capture: captured)
- src/containers/classifier-serving/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, numpy, onnxruntime, tokenizers, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 35
- Forks at capture: 4
- Last updated: 2026-12-02T19:57:46Z
- Last pushed: 2026-12-01T18:32:35Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-slemify)
- [README](https://github.com/aws-samples/sample-slemify/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-slemify/issues)
- [Releases](https://github.com/aws-samples/sample-slemify/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
