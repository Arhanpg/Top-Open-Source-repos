# aws-samples/sample-eks-vllm-gds-fsx-lustre

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-vllm-gds-fsx-lustre](https://github.com/aws-samples/sample-eks-vllm-gds-fsx-lustre)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-vllm-gds-fsx-lustre/blob/main/README.md)
- README blob SHA: 4974e30020ef62eef6a856d15ab49f6ba203fcda
- README bytes captured: 18656
- README truncated at capture limit: False
- Repository ID: 1394933926
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Accelerate vLLM model loading on Amazon EKS using InstantTensor and NVIDIA GPUDirect Storage (GDS) with Amazon FSx for Lustre

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:11:12+00:00

### Short excerpt (up to 300 words)

> When a vLLM replica One p5en.48xlarge - 8× An EKS-capable account with SG=$(aws ec2 create-security-group --group-name

### README headings

- Accelerate vLLM model loading on Amazon EKS using InstantTensor and NVIDIA GPUDirect Storage (GDS) with Amazon FSx for Lustre
- Disclaimer
- Introduction
- Why InstantTensor
- Architecture
- Measured Performance
- 8 vs 16 OSTs: 8 is the cost-effective choice
- Repository Structure
- Prerequisites
- Configuration
- Identity / region
- Capacity block reservation for the p5en.48xlarge, and the AZ it was granted in.
- Read the AZ off the reservation - blocks are not always in the first AZ of the Region.
- Existing VPC + subnets (two AZs; EKS control-plane minimum).
- Model
- S3 bucket (globally unique; public access blocked) and the container image
- Deployment
- Step 1: S3 bucket for the weights
- Step 2: Container image
- Step 3: FSx security group
- Step 4: FSx for Lustre, 8 OSTs
- Step 5: EKS cluster, staging node, cross-SG rules
- Step 6: Mount FSx, set striping, stage weights
- Step 7: Upload a copy to S3 (for the S3 arm)
- Step 8: GPU node on the capacity block
- Step 9: GDS host setup (run once, after the node is k8s-Ready)
- Step 10: FSx CSI driver + static PV/PVC
- Step 11: Run the three-arm benchmark
- Cleanup
- Remove Step 5's cross-SG rules first: while they exist, neither security group can be deleted.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> When a vLLM replica

### Architecture and design: Architecture

> One p5en.48xlarge - 8×

### Technology and requirements: Prerequisites

> An EKS-capable account with

### Limitations and security: Step 3: FSx security group

> SG=$(aws ec2 create-security-group --group-name

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| YAML | 12,615 |
| Shell | 7,101 |
| Dockerfile | 3,274 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- image/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-23T04:22:10Z
- Last pushed: 2026-09-29T14:23:15Z
- Topics: amazon-eks, deepseek, fsx-lustre, gpudirect-storage, llm-inference, model-loading, vllm

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-vllm-gds-fsx-lustre)
- [README](https://github.com/aws-samples/sample-eks-vllm-gds-fsx-lustre/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-vllm-gds-fsx-lustre/issues)
- [Releases](https://github.com/aws-samples/sample-eks-vllm-gds-fsx-lustre/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
