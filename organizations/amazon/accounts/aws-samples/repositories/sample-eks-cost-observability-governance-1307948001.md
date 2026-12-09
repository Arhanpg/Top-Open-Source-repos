# aws-samples/sample-eks-cost-observability-governance

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-cost-observability-governance](https://github.com/aws-samples/sample-eks-cost-observability-governance)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-cost-observability-governance/blob/main/README.md)
- README blob SHA: de9ea000762a171fa4442c2b9ea1392fd4795622
- README bytes captured: 18336
- README truncated at capture limit: False
- Repository ID: 1307948001
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:57:13+00:00

### Short excerpt (up to 300 words)

> AWS Split-Cost Allocation for You must have CUR ┌─────────────────┐ ┌──────────────────┐ ┌─────────────────┐ │ git clone https://github.com/aws-samples/sample-eks-cost-observability-governance.git cd

### README headings

- Cost Governance Operator
- Table of Contents
- Introduction
- What is the Cost Governance Operator?
- How It Works
- Key Benefits
- Features
- Cost Collection & Attribution
- Compliance & Governance
- Observability
- Architecture
- Components
- AWS Integration
- Prerequisites
- 1. EKS Cluster with Split-Cost Allocation
- 2. AWS Cost and Usage Reports (CUR 2.0)
- 3. Monitoring Stack (Prometheus + Grafana)
- Check Prometheus
- Check Grafana
- 4. Tools
- kubectl
- aws CLI
- docker
- make
- jq (for JSON parsing)
- 5. Permissions
- Installation
- Step 1: Clone repository and Install Dependencies
- Install Python dependencies (requires uv: https://docs.astral.sh/uv/)
- Step 1b: Run Integration Tests (Optional)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is the Cost Governance Operator?

> AWS Split-Cost Allocation for

### Getting started and usage: 2. AWS Cost and Usage Reports (CUR 2.0)

> You must have CUR

### Architecture and design: How It Works

> ┌─────────────────┐ ┌──────────────────┐ ┌─────────────────┐ │

### Technology and requirements: Step 1: Clone repository and Install Dependencies

> git clone https://github.com/aws-samples/sample-eks-cost-observability-governance.git cd

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 236,598 |
| Makefile | 20,150 |
| Shell | 6,061 |
| Dockerfile | 777 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: boto3, kopf, kubernetes, prometheus-client, pyyaml
- src/cost_governance_operator/Dockerfile (capture: captured)
- src/cost_governance_operator/requirements.txt (capture: captured) — dependency clues: boto3, idna, kopf, kubernetes, prometheus-client, pyyaml, requests, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-15T22:25:40Z
- Last pushed: 2026-11-05T23:35:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-cost-observability-governance)
- [README](https://github.com/aws-samples/sample-eks-cost-observability-governance/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-cost-observability-governance/issues)
- [Releases](https://github.com/aws-samples/sample-eks-cost-observability-governance/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
