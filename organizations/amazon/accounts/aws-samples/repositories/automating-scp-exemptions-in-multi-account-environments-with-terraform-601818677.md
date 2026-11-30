# aws-samples/automating-scp-exemptions-in-multi-account-environments-with-terraform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/automating-scp-exemptions-in-multi-account-environments-with-terraform](https://github.com/aws-samples/automating-scp-exemptions-in-multi-account-environments-with-terraform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/automating-scp-exemptions-in-multi-account-environments-with-terraform/blob/main/README.md)
- README blob SHA: 425128374745185f7388005f6d175e9910c6ac46
- README bytes captured: 33043
- README truncated at capture limit: False
- Repository ID: 601818677
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-29T23:57:24+00:00

### Short excerpt (up to 300 words)

> This library is licensed 1. Grant an SCP 1. **Temporary SCP exemption** SCP Exemption Resources 1. Administrators can request temporary

### README headings

- Automating SCP Exemptions in Multi-Account Environments with Terraform
- What is an SCP?
- SCP Exemption Solution Benefits
- SCP statement comparison:
- Using permanent exemptions
- Using principal tags for exemptions
- What is an SCP exemption?
- Here are some example use cases where customers require SCP exemptions:
- Here are some customer approaches for allowing SCP exemptions:
- SCP exemption approach using IAM principal tags
- Core concepts
- SCP statements
- Architecture Overview
- The architecture works as follows
- In the AWS organization root account:
- In the SCP Management Account (security account):
- High-Level Implementation Steps
- Pre-Requisites
- Deploy Solution
- Functionality Testing
- Extended Testing
- Implementation Guide
- Pre-Requisites
- Select account for deploying/managing the SCP Exemption solution
- Define List of SCP Exemption Tags
- Tag your break glass or other critical roles that require permanent exemptions
- Refactor existing SCP statements to use SCP exemption tag condition
- Apply SCP to prevent users from using exe-* tags
- Apply SCP to Protect SCP Exemption Resources in the SCP Exemption Management Account (Security account)
- Terraform Pre-Requisites

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This library is licensed

### Features and capabilities: Functionality Testing

> 1. Grant an SCP

### Getting started and usage: Examples of Correctly Formatted DynamoDB Item JSON

> 1. **Temporary SCP exemption**

### Architecture and design: Terraform Module Components

> SCP Exemption Resources 1.

### Limitations and security: In the SCP Management Account (security account):

> Administrators can request temporary

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 24,349 |
| Python | 9,261 |
| Shell | 3,883 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- db-stream-lambda/src/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 3
- Last updated: 2026-01-22T00:05:43Z
- Last pushed: 2023-10-25T22:28:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/automating-scp-exemptions-in-multi-account-environments-with-terraform)
- [README](https://github.com/aws-samples/automating-scp-exemptions-in-multi-account-environments-with-terraform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/automating-scp-exemptions-in-multi-account-environments-with-terraform/issues)
- [Releases](https://github.com/aws-samples/automating-scp-exemptions-in-multi-account-environments-with-terraform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
