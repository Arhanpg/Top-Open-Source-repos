# aws-samples/sample-network-topology-visualizer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-network-topology-visualizer](https://github.com/aws-samples/sample-network-topology-visualizer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-network-topology-visualizer/blob/main/README.md)
- README blob SHA: e516ced6992099256d59cd1134ad381b10fc0333
- README bytes captured: 23089
- README truncated at capture limit: False
- Repository ID: 1448090159
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Read-only, serverless sample that maps multi-account, multi-Region AWS network topology (VPC, Transit Gateway, Cloud WAN, VPN, Direct Connect and more) into a    self-contained HTML diagram, refreshed hourly in a private S3 bucket

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:17:49+00:00

### Short excerpt (up to 300 words)

> aws cloudformation deploy \ Collected resources: VPC, subnet, The shortest path to The monitoring account is **AWS CLI v2**, **bash** See SECURITY.md for how

### README headings

- NetworkTopology
- Architecture
- Key Features
- Monitoring and Utilization Queries
- Utilization Queries
- Prerequisites
- Quick Start
- 0. Set your values
- 1. Upload the deployment package (engine/ + renderer/ + buildspec.yml) to a private bucket
- If REGION is us-east-1, drop the --create-bucket-configuration option
- 2. Deploy Stack A (collector); takes a few minutes (about 2 minutes in our test)
- 3. Run the first collection now instead of waiting for the schedule, and wait for it to finish (usually 2 to 5 minutes)
- 4. Download the diagram and open out/index.html in a browser (only after the collection SUCCEEDED)
- Project Structure
- Estimated Costs
- Useful Commands
- Security
- Clean up
- Capture the bucket names first; the stack outputs disappear when the stacks are deleted
- 1. Stack C (if deployed), then its access-log bucket (kept by the stack)
- 2. Stack B in each source account (direct deployment)
- or, for an Organizations StackSet: instances first, then the StackSet (add --call-as DELEGATED_ADMIN from a delegated administrator)
- 3. Stack A
- 4. Artifact bucket (kept by Stack A; versioned, so every version is deleted)
- 5. Deployment package bucket (not created by a stack)
- Documentation
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 2. Deploy Stack A (collector); takes a few minutes (about 2 minutes in our test)

> aws cloudformation deploy \

### Features and capabilities: Key Features

> Collected resources: VPC, subnet,

### Getting started and usage: Quick Start

> The shortest path to

### Architecture and design: Architecture

> The monitoring account is

### Technology and requirements: Prerequisites

> **AWS CLI v2**, **bash**

### Limitations and security: Security

> See SECURITY.md for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 3,277,354 |
| JavaScript | 1,370,081 |
| Shell | 94,599 |
| CSS | 50,969 |
| HTML | 16,517 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- engine/pyproject.toml (capture: captured) — dependency clues: boto3, jsonschema, pytest, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-12-01T23:26:51Z
- Last pushed: 2026-12-04T10:00:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-network-topology-visualizer)
- [README](https://github.com/aws-samples/sample-network-topology-visualizer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-network-topology-visualizer/issues)
- [Releases](https://github.com/aws-samples/sample-network-topology-visualizer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
