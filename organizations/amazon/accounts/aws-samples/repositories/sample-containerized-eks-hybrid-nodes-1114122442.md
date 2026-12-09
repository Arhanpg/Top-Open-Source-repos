# aws-samples/sample-containerized-eks-hybrid-nodes

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-containerized-eks-hybrid-nodes](https://github.com/aws-samples/sample-containerized-eks-hybrid-nodes)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-containerized-eks-hybrid-nodes/blob/main/README.md)
- README blob SHA: e1eff624f728b30e24083e26227ca1273e49815c
- README bytes captured: 6534
- README truncated at capture limit: False
- Repository ID: 1114122442
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:29:36+00:00

### Short excerpt (up to 300 words)

> This EC2 instance serves A Linux machine running This EC2 instance serves

### README headings

- containerized-hybrid-nodes
- Prerequisites
- High-level setup and configuration instructions
- Provision an EKS cluster with [eksctl](https://docs.aws.amazon.com/eks/latest/eksctl/what-is-eksctl.html)
- Install the Tailscale agent on an EC2 instance in the EKS VPC/Cluster Security Groups
- Apply the Cilium Helm chart to the EKS cluster
- Install Tailscale on the remote machine where the containerized hyrbid node will run
- Configure Tailscale to advertise network routes
- Add VPC routes for the remote networks to the route tables in cluster VPC
- Add a rule to the cluster security group that allows traffic to/from the security group assigned to the Tailscale router (only required if the Tailscale router is not in the cluster security group)
- (Optional) Update EKS remote network configuration
- Update nodeConfig.yaml file
- Build and run the container image for containerized hybrid nodes
- Test and validate your configuration by deploying a pod to the containerized hyrbid node
- Resources used
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install the Tailscale agent on an EC2 instance in the EKS VPC/Cluster Security Groups

> This EC2 instance serves

### Technology and requirements: Prerequisites

> A Linux machine running

### Limitations and security: Install the Tailscale agent on an EC2 instance in the EKS VPC/Cluster Security Groups

> This EC2 instance serves

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 8,347 |
| Makefile | 1,354 |
| Dockerfile | 827 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 0
- Last updated: 2026-04-29T11:20:36Z
- Last pushed: 2026-01-09T02:13:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-containerized-eks-hybrid-nodes)
- [README](https://github.com/aws-samples/sample-containerized-eks-hybrid-nodes/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-containerized-eks-hybrid-nodes/issues)
- [Releases](https://github.com/aws-samples/sample-containerized-eks-hybrid-nodes/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
