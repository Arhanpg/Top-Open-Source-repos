# aws-samples/sample-fsx-lustre-gds-sharded-model-loading

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-fsx-lustre-gds-sharded-model-loading](https://github.com/aws-samples/sample-fsx-lustre-gds-sharded-model-loading)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-fsx-lustre-gds-sharded-model-loading/blob/main/README.md)
- README blob SHA: f74858b3371458779252974a9e7cdac154818450
- README bytes captured: 25205
- README truncated at capture limit: False
- Repository ID: 1237954894
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:36:26+00:00

### Short excerpt (up to 300 words)

> Standard LLM model loading sudo bash scripts/1-setup-gds.sh ┌─────────────────────────────────────────────────────────┐ │ Amazon FSx Before deploying this solution, SG=$(aws cloudformation describe-stacks --stack-name

### README headings

- Accelerate LLM Loading with GPUDirect Storage on Amazon FSx for Lustre
- Introduction
- Architecture
- Measured Performance
- Llama 3.1 405B Instruct (8-way TP, cold cache)
- Llama 3.1 70B Instruct (8-way TP, cold cache)
- Repository Structure
- Infrastructure and Setup
- AWS CloudFormation Templates
- Setup Scripts
- Model Loading Scripts
- Prerequisites
- Deployment
- Step 1: Deploy Infrastructure (two-stack approach)
- Option A: AWS CloudFormation (on-demand or spot only)
- Find the latest AWS Deep Learning AMIs (DLAMI) for Ubuntu 24.04 with NVIDIA drivers:
- Deploy GPU stack first (VPC, SG, IAM, instance)
- Deploy FSx for Lustre stack (imports subnet/SG from GPU stack)
- Option B: CLI launch with Capacity Block reservation
- 1. Deploy GPU stack for networking only (instance will fail — that's expected)
- 2. Get the subnet ID from the stack outputs
- 3. Get the security group ID from the stack outputs
- 4. Get the IAM instance profile name from the stack outputs
- 5. Build the 16-interface EFA network config for p5en.48xlarge
- (matches MaximumNetworkCards=16 on this instance type).
- 6. Launch with capacity-block market type and capture the instance ID
- 7. Get the primary network interface ID
- 8. Allocate an Elastic IP (multi-ENI instances don't auto-assign public IPs)
- 9. Associate the Elastic IP with the primary network interface
- 10. Deploy FSx for Lustre stack

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Standard LLM model loading

### Getting started and usage: 1. Build and install the GDS module (survives reboot):

> sudo bash scripts/1-setup-gds.sh

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────┐ │ Amazon FSx

### Technology and requirements: Prerequisites

> Before deploying this solution,

### Limitations and security: 3. Get the security group ID from the stack outputs

> SG=$(aws cloudformation describe-stacks --stack-name

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 16,509 |
| Python | 14,385 |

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
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-06T18:45:36Z
- Last pushed: 2026-05-19T22:22:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-fsx-lustre-gds-sharded-model-loading)
- [README](https://github.com/aws-samples/sample-fsx-lustre-gds-sharded-model-loading/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-fsx-lustre-gds-sharded-model-loading/issues)
- [Releases](https://github.com/aws-samples/sample-fsx-lustre-gds-sharded-model-loading/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
