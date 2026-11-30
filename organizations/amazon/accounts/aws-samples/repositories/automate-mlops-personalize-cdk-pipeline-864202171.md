# aws-samples/automate-mlops-personalize-cdk-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/automate-mlops-personalize-cdk-pipeline](https://github.com/aws-samples/automate-mlops-personalize-cdk-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/automate-mlops-personalize-cdk-pipeline/blob/main/README.md)
- README blob SHA: 8568150ada9d70342918db962a062644d1334756
- README bytes captured: 78241
- README truncated at capture limit: False
- Repository ID: 864202171
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-29T21:56:40+00:00

### Short excerpt (up to 300 words)

> Creates a Personalize ML The following procedures assumes

### README headings

- Automating Personalized Experiences with Machine Learning using AWS MLOps for Amazon Personalize
- Table of Contents
- Arhitecture
- AWS CDK Constructs
- Deployment
- Prerequisites
- 1. Download or clone this repo
- 2. Create a Python virtual environment for development
- 3. Configure AWS credentials using AWS CLI
- 4. Build the solution for deployment (Using AWS CDK)
- Define a stack
- Description
- Deploy the stack
- bootstrap CDK (required once - deploys a CDK bootstrap CloudFormation stack for assets)
- build the solution
- build and deploy the solution
- 5. Test the pipeline
- Create an Amazon S3 bucket to store the datasets
- Creating an IAM Role for Amazon Personalize
- Attaching an IAM Policy to the Role
- Modify the S3 bucket policy
- (Optional) Configure the Glue Job to create the output files
- (Optional) Upload input files for batchInference and batch segment jobs
- Create input configuration for Step Functions
- Property Details
- Run the pipeline

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Description

> Creates a Personalize ML

### Technology and requirements: Prerequisites

> The following procedures assumes

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 246,092 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-nag, constructs
- personalize/infrastructure/lambda/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-01T15:26:42Z
- Last pushed: 2026-02-26T00:23:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/automate-mlops-personalize-cdk-pipeline)
- [README](https://github.com/aws-samples/automate-mlops-personalize-cdk-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/automate-mlops-personalize-cdk-pipeline/issues)
- [Releases](https://github.com/aws-samples/automate-mlops-personalize-cdk-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
