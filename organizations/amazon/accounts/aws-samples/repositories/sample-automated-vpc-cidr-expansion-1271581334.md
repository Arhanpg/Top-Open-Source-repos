# aws-samples/sample-automated-vpc-cidr-expansion

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automated-vpc-cidr-expansion](https://github.com/aws-samples/sample-automated-vpc-cidr-expansion)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automated-vpc-cidr-expansion/blob/main/README.md)
- README blob SHA: a1f03c7c28e68ae35e9d79a3fd87cf12e4df337b
- README bytes captured: 17601
- README truncated at capture limit: False
- Repository ID: 1271581334
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless automation that detects VPC IP address exhaustion and expands capacity by adding secondary CIDRs and creating subnets using AWS Lambda, Step Functions, DynamoDB, and VPC IPAM.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:11:59+00:00

### Short excerpt (up to 300 words)

> Discovers all VPCs tagged Amazon EventBridge Schedule (5 AWS Serverless Application Model **Encryption at rest:** All

### README headings

- Automated VPC CIDR Expansion
- How it works
- What is automated (minimal intervention after setup)
- What you do manually (one-time setup)
- Architecture
- Security
- Accepted design decisions
- Three operating modes
- Prerequisites
- Project structure
- Deploy
- Configure
- Required VPC tags
- full_ipam mode
- ipam_subnets_only mode
- no_ipam mode
- What is auto-discovered (no manual config needed)
- Advanced: DynamoDB override
- Test
- Trigger expansion manually
- Verify expansion
- Check expansion history
- Dynamic subnet naming
- Notifications
- Self-healing behavior
- Cleanup
- Remove automation-created subnets (optional)
- List automation-created subnets
- Delete each subnet (after verifying no resources are using it)
- Remove secondary CIDRs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is automated (minimal intervention after setup)

> Discovers all VPCs tagged

### Architecture and design: Architecture

> Amazon EventBridge Schedule (5

### Technology and requirements: Prerequisites

> AWS Serverless Application Model

### Limitations and security: Security

> **Encryption at rest:** All

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 35,740 |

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
- Last updated: 2026-07-13T17:49:29Z
- Last pushed: 2026-07-06T16:37:04Z
- Topics: aws-vpc, cidr, dynamodb, ipam, lambda, networking, sam, serverless, step-functions

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automated-vpc-cidr-expansion)
- [README](https://github.com/aws-samples/sample-automated-vpc-cidr-expansion/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automated-vpc-cidr-expansion/issues)
- [Releases](https://github.com/aws-samples/sample-automated-vpc-cidr-expansion/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
