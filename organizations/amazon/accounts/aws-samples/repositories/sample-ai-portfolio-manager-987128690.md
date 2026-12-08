# aws-samples/sample-ai-portfolio-manager

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-portfolio-manager](https://github.com/aws-samples/sample-ai-portfolio-manager)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-portfolio-manager/blob/main/README.md)
- README blob SHA: 01cd8e0b7ffcbaf6c15e9ceab797cf3371359e12
- README bytes captured: 15456
- README truncated at capture limit: False
- Repository ID: 987128690
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:00:16+00:00

### Short excerpt (up to 300 words)

> This project leverages cloud mkdir -p lambda-layer/python pip AWS CLI installed and This project is provided

### README headings

- AI Portfolio Manager
- Overview
- Architecture
- Deployment Options
- Option 1: Direct Deployment with deploy.sh (Recommended)
- Prerequisites
- Deployment Steps
- Option 2: Manual Deployment
- 1. Create an IAM Role for Lambda Functions
- 2. Attach Required Policies to the IAM Role
- Basic Lambda execution permissions
- DynamoDB access
- S3 access
- SES access for email alerts
- 3. Create a Custom Policy for Amazon Bedrock
- 4. Create S3 Buckets
- Create deployment bucket
- Create portfolio data bucket
- 5. Create a Lambda Layer for Dependencies
- Create a directory and install the packages
- Zip the layer
- Create the layer
- 6. Clone the Repository
- 7. Create the Lambda Functions
- Navigate to the handlers directory
- Create stock-s3-processor Lambda function
- Create other Lambda functions similarly...
- 8. Set Up S3 Event Notifications
- Get the Lambda ARN
- Add permission for S3 to invoke the Lambda

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project leverages cloud

### Getting started and usage: Create a directory and install the packages

> mkdir -p lambda-layer/python pip

### Technology and requirements: Prerequisites

> AWS CLI installed and

### Limitations and security: Security Considerations

> This project is provided

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 80,762 |
| Shell | 28,574 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, numpy, pandas, python-dateutil, yfinance

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-06-15T08:46:58Z
- Last pushed: 2025-05-20T22:54:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-portfolio-manager)
- [README](https://github.com/aws-samples/sample-ai-portfolio-manager/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-portfolio-manager/issues)
- [Releases](https://github.com/aws-samples/sample-ai-portfolio-manager/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
