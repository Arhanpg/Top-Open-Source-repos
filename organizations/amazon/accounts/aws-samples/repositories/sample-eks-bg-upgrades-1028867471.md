# aws-samples/sample-eks-bg-upgrades

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-bg-upgrades](https://github.com/aws-samples/sample-eks-bg-upgrades)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-bg-upgrades/blob/main/README.md)
- README blob SHA: 255dbd325740f29c53f1ae050509271c53f1aea7
- README bytes captured: 14113
- README truncated at capture limit: False
- Repository ID: 1028867471
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:54:48+00:00

### Short excerpt (up to 300 words)

> Amazon EKS Blue/Green Upgrade 1. **Clone the Repository**: The blue/green deployment strategy AWS CLI configured with **IMPORTANT SECURITY WARNING**: The

### README headings

- EKS Blue/Green Upgrade Automation
- Table of Contents
- Overview
- Architecture
- Prerequisites
- Required Tools
- AWS Requirements
- Getting Started
- Install Node.js dependencies
- Install zx for script execution
- Deployment Modes
- Manual Mode (CI=false)
- Automated Mode (CI=true)
- Setup Process
- 1. Environment Configuration
- Get your AWS Account ID
- Create your local environment configuration
- 2. GitLab Infrastructure Setup
- Make scripts executable
- Initialize the environment
- Deploy GitLab infrastructure
- 3. Blue/Green Deployment Workflow
- For Manual Mode (CI=false):
- 1. Create base infrastructure
- 2. Deploy blue cluster with ArgoCD
- 3. Prepare for green cluster deployment
- 4. Deploy green cluster
- 5. Enable internal testing
- 6. Promote green cluster to production
- Optional: Rollback if needed

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Amazon EKS Blue/Green Upgrade

### Getting started and usage: Getting Started

> 1. **Clone the Repository**:

### Architecture and design: Architecture

> The blue/green deployment strategy

### Technology and requirements: AWS Requirements

> AWS CLI configured with

### Limitations and security: ⚠️ GitLab Security Considerations

> **IMPORTANT SECURITY WARNING**: The

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 101,382 |
| HCL | 32,637 |
| HTML | 19,516 |
| Smarty | 2,783 |
| Shell | 80 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @slack/web-api, dotenv, zx
- terraform/gitlab/gitlab/repo/workload/nginx-demo/Chart.yaml (capture: captured)
- terraform/gitlab/gitlab/repo/addons/charts/gitops-bridge/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-12-05T00:14:44Z
- Last pushed: 2026-02-11T18:13:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-bg-upgrades)
- [README](https://github.com/aws-samples/sample-eks-bg-upgrades/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-bg-upgrades/issues)
- [Releases](https://github.com/aws-samples/sample-eks-bg-upgrades/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
