# aws-samples/sample-kro-serverless-app-stack

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kro-serverless-app-stack](https://github.com/aws-samples/sample-kro-serverless-app-stack)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kro-serverless-app-stack/blob/main/README.md)
- README blob SHA: 3f63f7305db3d2d60a12d72f217caa580b8554da
- README bytes captured: 28011
- README truncated at capture limit: False
- Repository ID: 1219360941
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

KRO Deploy complete serverless applications on AWS with a single kubectl apply — using Kro, ACK, EKS Capabilities, and Crossplane on Kubernetes (Hybrid Kro Compositions pattern)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:31:15+00:00

### Short excerpt (up to 300 words)

> This repository implements a ACK installed via EKS kubectl apply -f prerequisites/crossplane-providers.yaml Before starting, ensure you See CONTRIBUTING for security

### README headings

- Kro Serverless Application Stack
- Table of Contents
- Overview
- The Sample Application
- Architecture
- Three-Layer Overview
- Cross-Controller Integration
- Deployment Flow
- What Gets Deployed
- Prerequisites
- Component Summary
- CLI Tools
- Cluster & Controllers
- Crossplane Providers
- AWS Resources
- IAM OIDC Provider
- Check if already associated
- If not found, associate it
- Crossplane Provider Setup
- 1. Apply runtime config (IRSA annotation for provider pods)
- 2. Install providers
- 3. Wait for HEALTHY
- 4. Apply ProviderConfig
- ACK CRD Differences: Helm vs EKS Capability
- Getting Started
- Step 1: Clone and Configure
- Copy and customize the environment template
- Source the environment
- Step 2: Deploy Shared Platform Resources
- Verify prerequisites are met

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This repository implements a

### Features and capabilities: ACK CRD Differences: Helm vs EKS Capability

> ACK installed via EKS

### Getting started and usage: 2. Install providers

> kubectl apply -f prerequisites/crossplane-providers.yaml

### Technology and requirements: Prerequisites

> Before starting, ensure you

### Limitations and security: Security

> See CONTRIBUTING for security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 181,804 |
| JavaScript | 31,168 |
| HTML | 26,976 |
| Python | 9,652 |
| CSS | 8,041 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda-code/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-08-14T15:47:14Z
- Last pushed: 2026-04-24T00:06:37Z
- Topics: ack, aws, aws-samples, cel, cloud-native, crd, crossplane, eks-capabilities, gitops, infrastructure-as-code, kro, kubernetes, platform-engineering, rgd

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kro-serverless-app-stack)
- [README](https://github.com/aws-samples/sample-kro-serverless-app-stack/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kro-serverless-app-stack/issues)
- [Releases](https://github.com/aws-samples/sample-kro-serverless-app-stack/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
