# aws-samples/sample-single-exchange-tokens-amazon-s3-objects-access

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-single-exchange-tokens-amazon-s3-objects-access](https://github.com/aws-samples/sample-single-exchange-tokens-amazon-s3-objects-access)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-single-exchange-tokens-amazon-s3-objects-access/blob/main/README.md)
- README blob SHA: 207f04f9edd6af121620715af9b37e24ac5b138a
- README bytes captured: 12684
- README truncated at capture limit: False
- Repository ID: 1198106038
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:36:24+00:00

### Short excerpt (up to 300 words)

> This solution implements a **Infrastructure as code (IaC) This solution implements a You must have the nox -s security

### README headings

- Single-exchange tokens for short-lived Amazon S3 presigned URLs with Terraform
- Prerequisites
- Deployment
- 1: Clone the repository
- 2: Review configuration
- terraform/terraform.tfvars
- 3: Make sure Docker is running
- 4: Initialize terraform
- 5: Review the deployment plan
- 6: Deploy the infrastructure
- 7: Verify deployment
- Test the solution using AWS CloudShell
- 1. Open CloudShell
- 2. Generate a token
- Set your API Gateway ID
- Get the resource ID for the /token endpoint
- Generate a token using AWS SigV4 signing
- View the response from Lambda
- 3. Exchange token for presigned URL
- Extract the token from the response
- Exchange the token for a presigned URL
- View the response containing the presigned URL
- 4. Verify single-use behavior
- Try to exchange again the same token as before
- Cleanup
- Troubleshooting
- Architecture overview
- Key features
- Development
- Set up development dependencies

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture overview

> This solution implements a

### Features and capabilities: Key features

> **Infrastructure as code (IaC)

### Architecture and design: Architecture overview

> This solution implements a

### Technology and requirements: Prerequisites

> You must have the

### Limitations and security: Run security scans

> nox -s security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 39,013 |
| HCL | 38,799 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/lambda/lambda_token/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-07-14T12:32:27Z
- Last pushed: 2026-05-06T17:49:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-single-exchange-tokens-amazon-s3-objects-access)
- [README](https://github.com/aws-samples/sample-single-exchange-tokens-amazon-s3-objects-access/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-single-exchange-tokens-amazon-s3-objects-access/issues)
- [Releases](https://github.com/aws-samples/sample-single-exchange-tokens-amazon-s3-objects-access/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
