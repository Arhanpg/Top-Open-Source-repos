# aws-samples/sample-platform-engineering-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-platform-engineering-on-eks](https://github.com/aws-samples/sample-platform-engineering-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-platform-engineering-on-eks/blob/main/README.md)
- README blob SHA: 51941459e585cb1bac97b55e1a0cfdecf13f66ce
- README bytes captured: 26642
- README truncated at capture limit: False
- Repository ID: 1145691586
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:16:38+00:00

### Short excerpt (up to 300 words)

> This project demonstrates an aws eks describe-capability \ This repository provides a AWS CLI (configured) Terraform This platform implements a

### README headings

- Platform Engineering Reference Architecture built on Amazon EKS
- Overview
- Architecture
- Directory Structure
- Components
- 1. Platform Cluster Module
- 2. GitOps Bootstrap
- 3. Multi-tenancy
- 4. Sample Application
- Quick Start
- Prerequisites
- 1. Configure Terraform Variables
- AWS profile name (configured in ~/.aws/config)
- AWS region for deployment
- Resource name prefix (to avoid name conflicts in AWS account)
- IAM Identity Center region (for Argo CD SSO authentication)
- IAM Identity Center instance ARN (for Argo CD SSO authentication)
- Identity Center groups to grant Argo CD admin permissions
- Key: group ID, Value: group name
- 2. Deploy the Cluster
- 3. Connect to the Cluster
- 4. Access Argo CD
- Set AWS region
- Get Argo CD URL
- 5. Push Code to CodeCommit Repositories
- Get CodeCommit repository URLs
- Create working directory
- Copy and push platform configuration
- Copy and push workload manifests
- Return to original directory

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates an

### Features and capabilities: Check Capability status

> aws eks describe-capability \

### Architecture and design: Platform Engineering Reference Architecture built on Amazon EKS

> This repository provides a

### Technology and requirements: Prerequisites

> AWS CLI (configured) Terraform

### Limitations and security: Security Model: Shared Responsibility

> This platform implements a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 27,764 |
| HTML | 8,897 |
| Makefile | 8,583 |
| Java | 3,621 |
| Shell | 2,441 |
| Go Template | 2,424 |
| Dockerfile | 809 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- apps/distribution-monitor/build.gradle (capture: captured)
- apps/distribution-monitor/Dockerfile (capture: captured)
- apps/distribution-monitor/Makefile (capture: captured)
- repositories/platform/charts/namespace-config/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 16
- Forks at capture: 7
- Last updated: 2026-10-01T21:33:03Z
- Last pushed: 2026-05-27T02:38:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-platform-engineering-on-eks)
- [README](https://github.com/aws-samples/sample-platform-engineering-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-platform-engineering-on-eks/issues)
- [Releases](https://github.com/aws-samples/sample-platform-engineering-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
