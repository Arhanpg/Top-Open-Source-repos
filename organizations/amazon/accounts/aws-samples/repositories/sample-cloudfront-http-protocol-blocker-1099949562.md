# aws-samples/sample-cloudfront-http-protocol-blocker

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloudfront-http-protocol-blocker](https://github.com/aws-samples/sample-cloudfront-http-protocol-blocker)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloudfront-http-protocol-blocker/blob/main/README.md)
- README blob SHA: c16bf8555c0602307adfe7ef8da3fed979f6e258
- README bytes captured: 6991
- README truncated at capture limit: False
- Repository ID: 1099949562
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:50:48+00:00

### Short excerpt (up to 300 words)

> This solution enforces HTTP/2 Client → CloudFront → AWS Account with CloudFront Lambda@Edge runs in AWS-managed

### README headings

- HTTP Protocol Blocker for AWS CloudFront
- Overview
- Architecture
- How It Works
- Key Components
- Lambda@Edge Function
- CloudFront Configuration
- Quick Test
- Test HTTP/1.1 (should return 403)
- Test HTTP/2 (should return 200)
- Expected Results
- HTTP/1.1 Request (Blocked)
- HTTP/2 Request (Allowed)
- Deployment
- Prerequisites
- Step 1: Create IAM Role
- Step 2: Deploy Lambda Function
- Create deployment package
- Create function
- Publish version
- Step 3: Add CloudFront Permission
- Step 4: Create Origin Request Policy
- Step 5: Configure CloudFront Distribution
- Production Deployment with VPC Origin
- Troubleshooting
- HTTP/1.1 Still Allowed (200 response)
- Verify trigger type
- Invalidate cache
- 503 Lambda Execution Error
- Check Lambda logs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This solution enforces HTTP/2

### Architecture and design: Architecture

> Client → CloudFront →

### Technology and requirements: Prerequisites

> AWS Account with CloudFront

### Limitations and security: Security Considerations

> Lambda@Edge runs in AWS-managed

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 1,793 |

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
- Last updated: 2026-03-24T10:05:46Z
- Last pushed: 2025-11-19T16:43:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloudfront-http-protocol-blocker)
- [README](https://github.com/aws-samples/sample-cloudfront-http-protocol-blocker/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloudfront-http-protocol-blocker/issues)
- [Releases](https://github.com/aws-samples/sample-cloudfront-http-protocol-blocker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
