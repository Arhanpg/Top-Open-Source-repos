# aws-samples/sample-fsx-ontap-metadata-catalog

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-fsx-ontap-metadata-catalog](https://github.com/aws-samples/sample-fsx-ontap-metadata-catalog)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-fsx-ontap-metadata-catalog/blob/main/README.md)
- README blob SHA: 584e6f02fa5c4f49e14b0f08e1c0ad75f05b7a52
- README bytes captured: 31076
- README truncated at capture limit: False
- Repository ID: 1244949025
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:38:04+00:00

### Short excerpt (up to 300 words)

> If you already have A scheduled Amazon EventBridge You need an AWS This is sample code,

### README headings

- Data discovery: Find what's on your Amazon FSx for NetApp ONTAP volumes
- Quick start
- 1. Set up
- 2. Configure
- 3. Deploy
- Build the Lambda packages (downloads pinned wheels)
- Bootstrap CDK if you haven't already in this account/region.
- If you've never used CDK before, see "First time using CDK?" below.
- Deploy the stack
- Prerequisites
- Tools on your workstation
- First time using CDK?
- Install Node.js 22+ (CDK is a Node.js package even when you write CDK in Python)
- macOS:    brew install node
- Linux:    follow https://nodejs.org/en/download
- Windows:  https://nodejs.org/en/download (Windows installer)
- Then install the CDK CLI globally
- And confirm
- IAM permissions
- AWS resources you need
- Network reachability cheat sheet
- Hardening: VPC-bound S3 Access Points
- Configuration
- Adding more volumes
- Network constraint
- Tuning
- Verifying the first scan
- Querying the catalog
- Cost
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> If you already have

### Architecture and design: Architecture

> A scheduled Amazon EventBridge

### Technology and requirements: Prerequisites

> You need an AWS

### Limitations and security: Security

> This is sample code,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 88,321 |
| Shell | 1,244 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, pyyaml
- lambda/committer/requirements.txt (capture: captured) — dependency clues: pyarrow, pyiceberg
- lambda/worker/requirements.txt (capture: captured) — dependency clues: pyarrow

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-16T17:30:18Z
- Last pushed: 2026-06-05T23:38:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-fsx-ontap-metadata-catalog)
- [README](https://github.com/aws-samples/sample-fsx-ontap-metadata-catalog/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-fsx-ontap-metadata-catalog/issues)
- [Releases](https://github.com/aws-samples/sample-fsx-ontap-metadata-catalog/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
