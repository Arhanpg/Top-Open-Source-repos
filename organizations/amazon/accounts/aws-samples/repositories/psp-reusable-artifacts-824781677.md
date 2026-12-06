# aws-samples/psp-reusable-artifacts

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/psp-reusable-artifacts](https://github.com/aws-samples/psp-reusable-artifacts)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/psp-reusable-artifacts/blob/main/README.md)
- README blob SHA: 37daf5a4e5ece9a03c55e6cb197f3bef7c025610
- README bytes captured: 16360
- README truncated at capture limit: False
- Repository ID: 824781677
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

PSP aims to accelerate the delivery of internal developer platforms (IDPs) for customers by providing a repository of reusable, production-ready artifacts. This repository contains Terraform templates for provisioning the control plane infrastructure, including an EKS cluster, GitOps tooling, and supporting resources. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:49:53+00:00

### Short excerpt (up to 300 words)

> idc_instance_arn = "arn:aws:sso:::instance/ssoins-1234567890abcdef"

### README headings

- Control Plane Operations Platform
- Documentation
- Repository Structure
- Deployment Order
- 0. Create Terraform Remote State Bucket
- 1. Spoke Account Preparation
- Replace REPLACE_WITH_HUB_ACCOUNT_ID with your actual hub account ID
- Allow ECR Cross-Account Replication
- Tag Spoke Subnets for EKS Auto Mode
- For public subnets (MapPublicIpOnLaunch=true)
- For private subnets (recommended for production)
- Enable GuardDuty EKS Runtime Monitoring
- Get the detector ID
- Enable EKS Runtime Monitoring (set EKS_ADDON_MANAGEMENT=DISABLED since the addon is managed by the platform)
- 2. Control Plane (Hub Account)
- Configure Variables
- AWS Region
- AWS CLI Profile (leave empty or remove for default credentials)
- Set to false for single-account deployments
- EKS Cluster
- VPC
- AWS Organizations
- CodeCommit repository name (ArgoCD GitOps source)
- IAM Identity Center (SSO) — used by ArgoCD capability
- ArgoCD RBAC — IAM Identity Center group IDs
- Spoke account (development environment)
- Tags
- Apply
- Adding a New Runtime
- Deploying an Application

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: IAM Identity Center (SSO) — used by ArgoCD capability

> idc_instance_arn = "arn:aws:sso:::instance/ssoins-1234567890abcdef"

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 97,724 |
| Shell | 7,270 |
| Dockerfile | 1,000 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agentcore-mcp/docker/argocd-mcp/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 53
- Forks at capture: 12
- Last updated: 2026-07-20T17:35:23Z
- Last pushed: 2026-07-08T12:56:03Z
- Topics: argocd, crossplane, eks, gitops, gitops-bridge, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/psp-reusable-artifacts)
- [README](https://github.com/aws-samples/psp-reusable-artifacts/blob/main/README.md)
- [Issues](https://github.com/aws-samples/psp-reusable-artifacts/issues)
- [Releases](https://github.com/aws-samples/psp-reusable-artifacts/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
