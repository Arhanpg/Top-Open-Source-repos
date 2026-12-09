# aws-samples/sample-mcp-registry-infrastructure

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mcp-registry-infrastructure](https://github.com/aws-samples/sample-mcp-registry-infrastructure)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mcp-registry-infrastructure/blob/main/README.md)
- README blob SHA: ca8e9ddf82b11700115eb479d7ccbe6f35d2df7a
- README bytes captured: 10072
- README truncated at capture limit: False
- Repository ID: 1185475890
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample AWS CloudFormation infrastructure for hosting a private MCP registry with S3, CloudFront, and optional WAF IP filtering or signed URL authentication.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:16:51+00:00

### Short excerpt (up to 300 words)

> This sample solution provides **Private S3 Bucket**: All AWS CLI configured with All public access blocked

### README headings

- MCP Registry Infrastructure
- Overview
- Architecture
- Features
- Prerequisites
- Quick Start
- 1. Deploy in Public Mode
- 2. Deploy with IP Restrictions
- 3. Deploy with Signed URL Authentication
- 4. Deploy with Signed URL + IP Filtering (Defense-in-Depth)
- Files
- Deploy Script Options
- MCP Registry Format
- Validating Your Registry File
- Updating the Registry
- CloudFormation Outputs
- Security
- S3 Bucket Security
- CloudFront Security
- WAF Security (Restricted Mode)
- Signed URL Security (Signed Mode)
- Signed URL Rotation
- Quick Rotation via Redeployment
- Zero-Downtime Rotation (Manual)
- Emergency Revocation
- Revoke immediately by switching to public mode
- Then redeploy with a fresh signed URL
- Recommended Rotation Schedule
- Troubleshooting
- Deployment Fails

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This sample solution provides

### Features and capabilities: Features

> **Private S3 Bucket**: All

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: S3 Bucket Security

> All public access blocked

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 41,890 |
| Shell | 32,486 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, cfn-lint, cryptography, hypothesis, pytest, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-05-25T21:11:35Z
- Last pushed: 2026-06-19T17:14:08Z
- Topics: aws, cloudformation, cloudfront, kiro, mcp, s3, security, waf

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mcp-registry-infrastructure)
- [README](https://github.com/aws-samples/sample-mcp-registry-infrastructure/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mcp-registry-infrastructure/issues)
- [Releases](https://github.com/aws-samples/sample-mcp-registry-infrastructure/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
