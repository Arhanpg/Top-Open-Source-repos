# aws-samples/document-processing-pipeline-for-regulated-industries

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/document-processing-pipeline-for-regulated-industries](https://github.com/aws-samples/document-processing-pipeline-for-regulated-industries)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/document-processing-pipeline-for-regulated-industries/blob/main/README.md)
- README blob SHA: 5b29f807ec86b2402bf6c6bdd804685d5a9d1f1e
- README bytes captured: 11043
- README truncated at capture limit: False
- Repository ID: 348511018
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A boilerplate solution for processing image and PDF documents for regulated industries, with lineage and pipeline operations metadata services.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T23:33:18+00:00

### Short excerpt (up to 300 words)

> This solution implements an To create the infrastructure, A Linux or MacOS-compatible See CONTRIBUTING for more

### README headings

- Document Processing Pipeline For Regulated Industries
- About
- Use Case
- Architecture
- Whole Pipeline: Figure 1
- Ingestion Module: Figure 2
- NLP Module: Figure 3
- OCR Module: Figure 4
- Metadata Services Module: Figure 5
- Requirements
- Installation
- Deployment
- To ensure all packages are up to date
- If any packages are outdated, or you think are missing, install/update them using the following command.
- Bootstrap CDK Application
- Deploy CDK Application
- When prompted for deploying changes, enter 'y' to agree to the resource creation
- Additional Comments
- Deletion
- When prompted for deploying changes, enter 'y' to agree to the resource creation
- Testing
- Extending this Solution
- Data Lake Applications
- Using other ML products for NLP and OCR
- Downstream Analytics
- Metadata Services Applications
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About

> This solution implements an

### Getting started and usage: Installation

> To create the infrastructure,

### Technology and requirements: Requirements

> A Linux or MacOS-compatible

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 87,119 |
| TypeScript | 19,262 |
| JavaScript | 971 |
| Shell | 383 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-dynamodb, @aws-cdk/aws-elasticsearch, @aws-cdk/aws-events-targets, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-event-sources, @aws-cdk/aws-sns, @aws-cdk/aws-sns-subscriptions, @aws-cdk/aws-sqs, @aws-cdk/cdk, @aws-cdk/core, @types/jest, @types/node, aws-cdk, jest, source-map-support, ts-jest, ts-node, typescript
- code/lambda_layer/metadata-services/python/requirements.txt (capture: captured) — dependency clues: aws-requests-auth, boto3, botocore, requests-aws4auth
- code/lambda_layer/pipeline/python/requirements.txt (capture: captured) — dependency clues: aws-requests-auth, boto3, botocore, elasticsearch, requests-aws4auth

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 69
- Forks at capture: 15
- Last updated: 2026-10-31T11:46:19Z
- Last pushed: 2021-10-25T15:24:50Z
- Topics: amazon-comprehend, amazon-dynamodb, amazon-elasticsearch-service, amazon-s3, amazon-sns, amazon-sqs, amazon-textract, amazon-web-services, aws, aws-cdk, aws-lambda, cdk, data-analytics, data-governance, data-lineage, image-processing, image-processing-python, machine-learning, pdf-processing, processing-pipelines

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/document-processing-pipeline-for-regulated-industries)
- [README](https://github.com/aws-samples/document-processing-pipeline-for-regulated-industries/blob/main/README.md)
- [Issues](https://github.com/aws-samples/document-processing-pipeline-for-regulated-industries/issues)
- [Releases](https://github.com/aws-samples/document-processing-pipeline-for-regulated-industries/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
