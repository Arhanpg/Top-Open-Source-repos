# aws-samples/sample-simple-cloudfront-api-keys-with-lambda

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-simple-cloudfront-api-keys-with-lambda](https://github.com/aws-samples/sample-simple-cloudfront-api-keys-with-lambda)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-simple-cloudfront-api-keys-with-lambda/blob/main/README.md)
- README blob SHA: 8978402b419794efccf6b2639b74aaff07dfc800
- README bytes captured: 12974
- README truncated at capture limit: False
- Repository ID: 1205342778
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:34:00+00:00

### Short excerpt (up to 300 words)

> The Lambda@Edge function examines CloudFront Request ↓ Lambda@Edge 1. **AWS CLI**: Installed This code is PROOF

### README headings

- CloudFront Lambda@Edge API Key POC
- Security Considerations
- Overview
- Architecture
- DynamoDB Table Schema
- Files
- Prerequisites
- Installation & Deployment
- Option 1: Automated Deployment (Recommended)
- Option 2: Manual Deployment
- Step 1: Create DynamoDB Table
- Step 2: Create IAM Role
- Create the role
- Create and attach the policy
- Attach policy to role (replace ACCOUNT_ID with your AWS account ID)
- Step 3: Deploy Lambda Function
- Package the function
- Create the function (replace ROLE_ARN with your role ARN)
- Publish a version
- Step 4: Configure CloudFront
- Testing
- Automated Testing with test_endpoint.sh
- Add Test Data to DynamoDB
- Manual Testing with cURL
- Managing Keys
- Add a New Key
- Disable a Key
- Enable a Key
- Delete a Key
- Monitoring

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The Lambda@Edge function examines

### Architecture and design: Architecture

> CloudFront Request ↓ Lambda@Edge

### Technology and requirements: Prerequisites

> 1. **AWS CLI**: Installed

### Limitations and security: Security Considerations

> This code is PROOF

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 14,488 |
| PHP | 12,273 |
| Python | 6,890 |
| CSS | 5,340 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- deployment/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-16T18:55:57Z
- Last pushed: 2026-04-30T18:48:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-simple-cloudfront-api-keys-with-lambda)
- [README](https://github.com/aws-samples/sample-simple-cloudfront-api-keys-with-lambda/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-simple-cloudfront-api-keys-with-lambda/issues)
- [Releases](https://github.com/aws-samples/sample-simple-cloudfront-api-keys-with-lambda/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
