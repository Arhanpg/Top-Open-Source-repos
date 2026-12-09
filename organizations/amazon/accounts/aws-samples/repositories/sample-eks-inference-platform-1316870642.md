# aws-samples/sample-eks-inference-platform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-inference-platform](https://github.com/aws-samples/sample-eks-inference-platform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-inference-platform/blob/main/README.md)
- README blob SHA: 4c9809e0e3b3e302d39af4f496d327f83ffdc204
- README bytes captured: 30166
- README truncated at capture limit: False
- Repository ID: 1316870642
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:04:49+00:00

### Short excerpt (up to 300 words)

> 0. Create a **GitHub Baseline EKS Cluster via **Tools** (on the machine

### README headings

- Self-Service Inference Platform on Amazon EKS
- Architecture
- Custom Dashboard
- Prerequisites
- Quick start
- edit terraform/00.global/vars/dev.tfvars - fill every REPLACE marker e.g. `gitops_repo_url` (your fork), `region` and `cluster_endpoint_public_access_cidrs` (your operator IP/CIDR - **required**)
- In case of using EKS Managed Capabilities `eks_capabilities = true`: Your Identity Center ARN + **its region** (`argocd_idc_region`, may differ from `region`) + your **SSO user id** (`argocd_rbac_mappings`),
- platformctl reads `region` from dev.tfvars and pins AWS_REGION for you.
- in a second terminal:
- See what's invokable in your region/partition (alias, invocation id, pricing):
- Enroll one: resolves the region/partition-correct invocation id (a cross-region
- inference profile where one exists, else the base model id) + per-token price,
- commits a BedrockModel CR, and litellm-sync registers it on the /v1 API.
- `new-model` right-sizes it and ships it end to end:
- - reads the model's config from Hugging Face and computes its VRAM +
- tensor-parallelism needs;
- - picks a cost-ranked GPU instance type allowed by your Karpenter NodePools;
- - scaffolds the matching endpoint CRD - VLLMEndpoint, or an LLMDEndpoint /
- LLMDDisaggEndpoint for the llm-d scale tier (--tier, else auto-selected);
- - with --deploy: writes it to workloads/models/inference/<name>.yaml
- (llm-d tiers: workloads/scale-models/<name>.yaml), then git commits +
- pushes and nudges ArgoCD to sync.
- ArgoCD applies it -> Karpenter provisions a GPU node -> vLLM loads the model
- -> LiteLLM registers it on the /v1 API.
- Credentials
- AWS European Sovereign Cloud
- Beyond the basics
- Upgrading
- Cleanup
- If `down` stops

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> 0. Create a **GitHub

### Architecture and design: Architecture

> Baseline EKS Cluster via

### Technology and requirements: Prerequisites

> **Tools** (on the machine

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,141,964 |
| HCL | 244,480 |
| Shell | 127,858 |
| HTML | 108,870 |
| Makefile | 13,979 |
| JavaScript | 2,890 |
| Smarty | 966 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- terraform/Makefile (capture: captured)
- argocd/bootstrap/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 3
- Last updated: 2026-10-23T06:04:28Z
- Last pushed: 2026-12-03T07:33:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-inference-platform)
- [README](https://github.com/aws-samples/sample-eks-inference-platform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-inference-platform/issues)
- [Releases](https://github.com/aws-samples/sample-eks-inference-platform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
