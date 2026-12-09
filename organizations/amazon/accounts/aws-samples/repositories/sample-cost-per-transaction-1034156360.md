# aws-samples/sample-cost-per-transaction

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cost-per-transaction](https://github.com/aws-samples/sample-cost-per-transaction)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cost-per-transaction/blob/main/README.md)
- README blob SHA: 7c317111c287ef19333db0415ada551da7606695
- README bytes captured: 12572
- README truncated at capture limit: False
- Repository ID: 1034156360
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A cost intelligence solution that correlates application performance traces with Infrastructure costs, providing unprecedented transaction-level visibility to drive strategic business decisions.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:39:12+00:00

### Short excerpt (up to 300 words)

> The **architecture** consists of The **architecture** consists of 1. **AWS CLI** configured aws cloudformation create-stack \

### README headings

- Architecture Overview
- 🛡️ **Infrastructure Components**
- 📁 Repository Structure
- CloudFormation Nested Stacks
- Lambda Functions
- X-Ray Extraction Function
- Hotel Trace Generator Function
- Glue ETL Jobs
- Prep Trace Data for TCO_TBM
- ETL Final With Athena Only
- CRS RMS and Hotels
- Amplify App
- Deployment Instructions
- Prerequisites
- 🚀 Deployment Instructions
- ⚠️ **IMPORTANT: Prerequisites**
- 🔐 **Step-by-Step Deployment**
- 1. 🔒 Prepare Lambda Function Packages
- Package X-Ray Extraction Lambda
- Package Hotel Trace Generator Lambda
- 2. Create S3 Deployment Bucket
- Replace YOUR-ACCOUNT-ID with your actual AWS account ID
- 3. Upload Lambda Packages and Glue Scripts
- Upload Lambda packages
- Upload Glue scripts
- 4. 🛡️ Deploy CloudFormation Stack
- Deploy the main stack with hardened security controls
- Monitor deployment progress
- Verify security controls are active
- 5. Deploy Nested Stacks (Alternative Approach)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> The **architecture** consists of

### Architecture and design: Architecture Overview

> The **architecture** consists of

### Technology and requirements: Prerequisites

> 1. **AWS CLI** configured

### Limitations and security: Deploy the main stack with hardened security controls

> aws cloudformation create-stack \

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 55,452 |
| JavaScript | 45,631 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- amplify-app/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, aws-amplify, react, react-dom, react-router-dom, react-scripts, web-vitals
- lambda-functions/hotel-trace-generator/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, botocore, faker
- lambda-functions/xray-extraction/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2025-11-14T19:08:11Z
- Last pushed: 2025-11-14T19:08:07Z
- Topics: aws-amplify, aws-cost-explorer, aws-glue, aws-lambda, aws-quicksight, aws-s3, aws-x-ray

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cost-per-transaction)
- [README](https://github.com/aws-samples/sample-cost-per-transaction/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cost-per-transaction/issues)
- [Releases](https://github.com/aws-samples/sample-cost-per-transaction/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
