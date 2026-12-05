# aws-samples/eks-automated-multiaz-floating-ip

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/eks-automated-multiaz-floating-ip](https://github.com/aws-samples/eks-automated-multiaz-floating-ip)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/eks-automated-multiaz-floating-ip/blob/main/README.md)
- README blob SHA: 63b0b5abd3ed26a757fc1e6c627d4ccf809c86a4
- README bytes captured: 12388
- README truncated at capture limit: False
- Repository ID: 576434973
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:37:00+00:00

### Short excerpt (up to 300 words)

> This post explains the patterns to deploy a Multus based workload using floating/virtual IPs. These floating IPs can failover across AZs as we define more

### README headings

- Automated Floating/Virtual IP MultiAZ solution on EKS
- Infra Setup
- Pre-requisite
- EKS Node group setup
- Multi AZ Floating IP Solution on EKS
- Container Image preparation
- Container Configuration using Config map
- Solution 1: Using non-VPC Floating IP Addresses
- Multus Network Attachment - non-VPC Floating IP Addresses
- Floating IP (vipmanager) container deployment
- vipmanager as initContainer
- vipmanager as sidecar container
- Solution 2: Using VPC Floating IP Addresses
- Multus Network Attachment - VPC Floating IP Addresses
- Floating IP (vipmanager) container deployment
- vipmanager as initContainer
- vipmanager as sidecar container
- Cleanup
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Automated Floating/Virtual IP MultiAZ solution on EKS

> This post explains the patterns to deploy a Multus based workload using floating/virtual IPs. These floating IPs can failover across AZs as we define more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 20,057 |
| Shell | 627 |
| Dockerfile | 353 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: boto3, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 2
- Last updated: 2025-03-26T21:16:17Z
- Last pushed: 2025-03-26T21:16:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/eks-automated-multiaz-floating-ip)
- [README](https://github.com/aws-samples/eks-automated-multiaz-floating-ip/blob/main/README.md)
- [Issues](https://github.com/aws-samples/eks-automated-multiaz-floating-ip/issues)
- [Releases](https://github.com/aws-samples/eks-automated-multiaz-floating-ip/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
