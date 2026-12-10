# aws-samples/sample-payment-processing-with-lambda-durable-functions

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-payment-processing-with-lambda-durable-functions](https://github.com/aws-samples/sample-payment-processing-with-lambda-durable-functions)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-payment-processing-with-lambda-durable-functions/blob/main/README.md)
- README blob SHA: d1a94126b95344cad4efa58749a2bb7651525ad6
- README bytes captured: 14913
- README truncated at capture limit: False
- Repository ID: 1173788637
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:03:50+00:00

### Short excerpt (up to 300 words)

> The solution implements a The payments-business-rules Lambda leverages Mock Payment → DynamoDB 1. **AWS Account and See CONTRIBUTING for more

### README headings

- Building Payments Processing with Lambda Durable Functions
- Overview
- Architecture
- Pipeline Stages
- Durable Function Features Used
- Encryption with Customer Managed Keys (CMK)
- Associating the CMK with the durable function
- Prerequisites
- Repository Structure
- Getting Started
- Step 1: Clone the Repository
- Step 2: Run Unit Tests (Optional)
- Step 3: Deploy with Terraform
- Step 4: Verify Durable Function Configuration
- Step 5: Associate the CMK with the Durable Function
- Step 6: Execute a Test Payment
- Step 7: Verify Results
- Clean Up
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The solution implements a

### Features and capabilities: Durable Function Features Used

> The payments-business-rules Lambda leverages

### Architecture and design: Architecture

> Mock Payment → DynamoDB

### Technology and requirements: Prerequisites

> 1. **AWS Account and

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 51,368 |
| Python | 29,616 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- source/lambda-src/business-rules/requirements.txt (capture: captured) — dependency clues: aws-durable-execution-sdk-python, boto3, botocore
- source/lambda-src/dedup/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- source/lambda-src/enrich/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- source/lambda-src/fxchecker/requirements.txt (capture: captured) — dependency clues: boto3, botocore
- source/lambda-src/posting/requirements.txt (capture: captured) — dependency clues: boto3, botocore, requests
- source/lambda-src/visa-mock/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-29T17:20:44Z
- Last pushed: 2026-09-29T17:33:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-payment-processing-with-lambda-durable-functions)
- [README](https://github.com/aws-samples/sample-payment-processing-with-lambda-durable-functions/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-payment-processing-with-lambda-durable-functions/issues)
- [Releases](https://github.com/aws-samples/sample-payment-processing-with-lambda-durable-functions/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
