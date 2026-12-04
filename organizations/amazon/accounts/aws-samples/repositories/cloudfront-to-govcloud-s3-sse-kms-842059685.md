# aws-samples/cloudfront-to-govcloud-s3-sse-kms

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cloudfront-to-govcloud-s3-sse-kms](https://github.com/aws-samples/cloudfront-to-govcloud-s3-sse-kms)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cloudfront-to-govcloud-s3-sse-kms/blob/main/README.md)
- README blob SHA: 7be538cc7c30fb0e3d0e3b14200f53527e39fddb
- README bytes captured: 9861
- README truncated at capture limit: False
- Repository ID: 842059685
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This solutions is to enable domain name file access to a Amazon Simple Storage Service (Amazon S3) bucket with SSE-KMS encryption located in a GovCloud region.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:29:46+00:00

### Short excerpt (up to 300 words)

> The solution uses a The edge_redirect.py function implements 1. AWS Cloud Development **Parameter Validation**: Validates incoming

### README headings

- Using Amazon CloudFront to Distribute GovCloud Amazon S3 (SSE-KMS) Files
- Problem Statement
- Solution Overview
- Architecture
- Request Flow
- Key Components
- Account 1 (GovCloud)
- Account 2 (Commercial)
- Lambda@Edge Redirect Functionality
- Core Functions
- `get_api_gateway_url_from_parameter_store()`
- `call_api_gateway(api_gateway_url, params)`
- `lambda_handler(event, context)`
- Security Features
- Performance Optimizations
- Requirements
- Prerequisites
- Setup
- Step 1: Clone Repository
- Step 2: Deploy Account 1 (GovCloud)
- Step 3: Deploy Account 2 (Commercial)
- Testing the Solution
- Step 1: Basic Functionality Test
- Step 2: Upload and Test Custom Files
- Step 3: Validate Security
- Troubleshooting
- Common Issues
- Debug Steps
- Useful commands
- Resource Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> The solution uses a

### Features and capabilities: Lambda@Edge Redirect Functionality

> The edge_redirect.py function implements

### Technology and requirements: Requirements

> 1. AWS Cloud Development

### Limitations and security: Security Features

> **Parameter Validation**: Validates incoming

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 8,574 |
| Python | 4,427 |
| JavaScript | 1,291 |
| HTML | 208 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- account1-govcloud/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- account2-cloudfront/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-06-30T18:16:38Z
- Last pushed: 2025-10-22T20:04:36Z
- Topics: cloudfront, edge-computing, govcloud, lambda, sse-kms

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cloudfront-to-govcloud-s3-sse-kms)
- [README](https://github.com/aws-samples/cloudfront-to-govcloud-s3-sse-kms/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cloudfront-to-govcloud-s3-sse-kms/issues)
- [Releases](https://github.com/aws-samples/cloudfront-to-govcloud-s3-sse-kms/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
