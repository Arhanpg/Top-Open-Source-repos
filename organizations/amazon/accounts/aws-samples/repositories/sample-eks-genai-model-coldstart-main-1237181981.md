# aws-samples/sample-EKS-GenAI-Model-ColdStart-Main

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-EKS-GenAI-Model-ColdStart-Main](https://github.com/aws-samples/sample-EKS-GenAI-Model-ColdStart-Main)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-EKS-GenAI-Model-ColdStart-Main/blob/main/README.md)
- README blob SHA: 0e702357afaa5b2ba17c5de2d2a21b13d30b51b2
- README bytes captured: 21860
- README truncated at capture limit: False
- Repository ID: 1237181981
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:59:36+00:00

### Short excerpt (up to 300 words)

> When scaling vLLM inference ./scripts/benchmark-coldstart.sh --mode cached --scale-to ┌─────────────────────────────────────────────────────────────────────────────┐ │ AWS VPC AWS CLI configured with Restrict the public EKS

### README headings

- EKS GenAI Model Cold Start Optimization
- Overview
- Architecture
- Key components
- How caching works
- Supported instance types
- Prerequisites
- Project structure
- Deployment
- 1. Provision infrastructure
- 2. Configure kubectl
- 3. Deploy the PVC and vLLM server
- Gated models
- Cold start optimization strategies
- 1. Shared model and compilation cache
- 2. NFS mount tuning
- 3. Startup probes
- 4. Environment variable tuning
- 5. vLLM server flags
- Benchmarking
- Usage
- Options
- How it works
- Verified numbers
- Configuration
- Node pool configuration
- Storage configuration
- Terraform variables
- Troubleshooting
- Init container fails

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> When scaling vLLM inference

### Getting started and usage: Usage

> ./scripts/benchmark-coldstart.sh --mode cached --scale-to

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────────────┐ │ AWS VPC

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security considerations for production

> Restrict the public EKS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 15,205 |
| Shell | 11,643 |
| Python | 6,037 |
| Smarty | 309 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-23T23:46:33Z
- Last pushed: 2026-05-18T22:39:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-EKS-GenAI-Model-ColdStart-Main)
- [README](https://github.com/aws-samples/sample-EKS-GenAI-Model-ColdStart-Main/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-EKS-GenAI-Model-ColdStart-Main/issues)
- [Releases](https://github.com/aws-samples/sample-EKS-GenAI-Model-ColdStart-Main/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
