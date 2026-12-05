# aws-samples/hybrid-eks-cp-localzone

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/hybrid-eks-cp-localzone](https://github.com/aws-samples/hybrid-eks-cp-localzone)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/hybrid-eks-cp-localzone/blob/main/README.md)
- README blob SHA: 383d38bfe95cf63795b38ce04a7b8a321251635c
- README bytes captured: 27033
- README truncated at capture limit: False
- Repository ID: 638211952
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:35:37+00:00

### Short excerpt (up to 300 words)

> This solution enables you curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.28.11/2024-07-12/bin/linux/amd64/kubectl openssl An AWS account, IAM See CONTRIBUTING for more

### README headings

- Extend Amazon EKS to AWS Local Zones
- Solution Overview
- Amazon EKS Cluster Deployment using Local Zones
- Prerequisites
- Download and extract the latest release of eksctl with the following
- Install kubectl for the self-managed nodes at the Local Zones side.
- Install jq
- Install helm
- Create an EC2 key pair [optional], if you decided to use existing one please make sure to update the CloudFormation parameter KeyPairName-
- assume role
- Set the AWS credentials as environment variables
- Walkthrough
- Step 1: Create the topology along EKS cluster in the Region
- Step 2: Deploy and setup the self-managed node
- Step 3: Installing the AWS Load Balancer Controller add-on
- Step 4: Deploy two sample application to the Region and to the Local Zones
- Troubleshooting
- Optional Step 5: Configure Route 53 failover for high availability
- Clean up
- Conclusion
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> This solution enables you

### Getting started and usage: Install kubectl for the self-managed nodes at the Local Zones side.

> curl -O https://s3.us-west-2.amazonaws.com/amazon-eks/1.28.11/2024-07-12/bin/linux/amd64/kubectl openssl

### Technology and requirements: Prerequisites

> An AWS account, IAM

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Unknown | Not captured |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-02-04T22:56:07Z
- Last pushed: 2024-08-21T06:37:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/hybrid-eks-cp-localzone)
- [README](https://github.com/aws-samples/hybrid-eks-cp-localzone/blob/main/README.md)
- [Issues](https://github.com/aws-samples/hybrid-eks-cp-localzone/issues)
- [Releases](https://github.com/aws-samples/hybrid-eks-cp-localzone/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
