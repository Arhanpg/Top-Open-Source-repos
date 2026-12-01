# aws-samples/aws-cloudwan-attachment-manager

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-cloudwan-attachment-manager](https://github.com/aws-samples/aws-cloudwan-attachment-manager)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-cloudwan-attachment-manager/blob/main/README.md)
- README blob SHA: e754636922609c8231d4da412dd6c6acb542213c
- README bytes captured: 13010
- README truncated at capture limit: False
- Repository ID: 808390150
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T04:49:34+00:00

### Short excerpt (up to 300 words)

> apt update && apt The following AWS account See CONTRIBUTING for more

### README headings

- Attachment Management to  AWS Cloud WAN
- Table of Content
- Prerequisites
- Operating System
- Update and install basic tools
- Install brew
- Install AWS CLI and SAM
- AWS account requirements
- 1. Modify the AWS Cloud WAN Core network policy (i.e. segments and association method)
- 2. Create a Service Control Policy (SCP) to prevent user accounts from using the segment association tag
- 3. Create an AWS Identity and Access Management (IAM) role in the AWS Management Account which allows the querying of AWS Account Tags from the Central Network account
- 4. User accounts are tagged with the appropriate route segment / domain tag, as part of the account vending process
- Supported Regions (if applicable)
- Deployment Steps
- Build the lambda and deploy the cloudformation stack
- Let's grab the outputs
- Set the variables with your correct values
- Copy the vpc segment address map to be packaged with the lambda
- Build the lambda and deploy the cloudformation stack
- Deployment Validation
- Cleanup
- Security
- Authors
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Update and install basic tools

> apt update && apt

### Technology and requirements: AWS account requirements

> The following AWS account

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 30,593 |
| TypeScript | 15,068 |
| HCL | 12,191 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- source/attachment-manager/lambda/attachment_manager/requirements.txt (capture: captured) — dependency clues: boto3, futures3, ipaddress, pytest, pyyaml
- source/network-manager-events/lambda/sns_publish_attributes/requirements.txt (capture: captured) — dependency clues: boto3, pytest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-01-21T23:06:35Z
- Last pushed: 2024-07-15T17:19:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-cloudwan-attachment-manager)
- [README](https://github.com/aws-samples/aws-cloudwan-attachment-manager/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-cloudwan-attachment-manager/issues)
- [Releases](https://github.com/aws-samples/aws-cloudwan-attachment-manager/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
