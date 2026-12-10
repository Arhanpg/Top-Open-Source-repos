# aws-samples/sample-multi-party-approval-for-aws-resource-deletions

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-party-approval-for-aws-resource-deletions](https://github.com/aws-samples/sample-multi-party-approval-for-aws-resource-deletions)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-party-approval-for-aws-resource-deletions/blob/main/README.md)
- README blob SHA: 4b94deddc1f557e0bebbf3b12eb14d2935185c13
- README bytes captured: 37490
- README truncated at capture limit: False
- Repository ID: 1459302193
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample demonstrates how to require multi-party approval for AWS resource deletions across the console, CLI, and infrastructure as code, using AWS Organizations SCPs, AWS Systems Manager Automation approvals, and AWS CloudTrail to verify each approver. Multi-account, multi-Region, built with AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T08:56:36+00:00

### Short excerpt (up to 300 words)

> An approval step enforced Requests are opened, approved An AWS Organization with **Management account.** SCPs do

### README headings

- DeletionGuard: multi-party approval for AWS resource deletions
- Overview
- At a glance
- How a deletion works
- What is protected
- Prerequisites
- Configuration
- Identity providers: IAM Identity Center, AD FS, Okta, Microsoft Entra ID
- IAM Identity Center (with any external IdP, including AD FS)
- SAML federation directly with IAM (AD FS, Okta, Entra ID)
- Terraform build image
- Deploy
- PowerShell
- Bash
- Usage
- Delete one resource from the console
- Delete one resource from the CLI
- Terraform destroy, or an apply that deletes or replaces resources
- Approve or reject from the console
- Approve or reject from the CLI
- Audit
- Monitoring blocked attempts
- Tested on a live organization
- Validate in a sandbox before production
- FAQ and troubleshooting
- Requesting
- Approving
- Operating
- Deploying
- Limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> An approval step enforced

### Getting started and usage: Usage

> Requests are opened, approved

### Technology and requirements: Prerequisites

> An AWS Organization with

### Limitations and security: Limitations

> **Management account.** SCPs do

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 86,453 |
| TypeScript | 76,880 |
| PowerShell | 17,188 |
| Shell | 12,917 |
| JavaScript | 159 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-16T08:22:40Z
- Last pushed: 2026-11-16T08:24:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-party-approval-for-aws-resource-deletions)
- [README](https://github.com/aws-samples/sample-multi-party-approval-for-aws-resource-deletions/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-party-approval-for-aws-resource-deletions/issues)
- [Releases](https://github.com/aws-samples/sample-multi-party-approval-for-aws-resource-deletions/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
