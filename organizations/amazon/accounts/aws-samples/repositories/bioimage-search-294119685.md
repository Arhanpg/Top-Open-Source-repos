# aws-samples/bioimage-search

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/bioimage-search](https://github.com/aws-samples/bioimage-search)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/bioimage-search/blob/master/README.md)
- README blob SHA: 948d4ce9ce9006c56442161031e8e1e1255e6d64
- README bytes captured: 32057
- README truncated at capture limit: False
- Repository ID: 294119685
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T09:49:46+00:00

### Short excerpt (up to 300 words)

> This is a "Proof This project was motivated See CONTRIBUTING for more

### README headings

- Blog - Under Construction
- Bioimage Search
- Project Summary
- What is this Project Useful For?
- Architecture and Design
- Security
- License
- BBBC-021 Embedding Training + Search Walkthrough
- Create account and create role with Admin privileges.
- Cloud9 Setup
- SageMaker Studio Setup
- Setup Bioimage Search Development Environment
- Download BBBC-021 Dataset Using CDK
- Create and Configure S3 Buckets
- Deploy Bioimage Search
- Configure Bioims CLI
- Initialize Configuration
- Configure BBBC-021 Datasets Env
- Create BBBC-021 Plate Manifests
- Create Embedding
- Populate Label Table
- Copy training script to Resource Bucket
- Compute image processing steps and train ‘baseline’ model
- Compute Embeddings for Baseline Model
- Inspect Baseline Training results with SageMaker Notebook
- Create and Upload Compound Image Filter Lists
- Train MOA-specific Models
- Compute MOA Model Embeddings
- Upload MOA Embeddings to Search Service
- Generate Tags

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Project Summary

> This is a "Proof

### Architecture and design: Architecture and Design

> This project was motivated

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 4,835,855 |
| TypeScript | 222,513 |
| Python | 192,705 |
| Java | 20,455 |
| Shell | 9,674 |
| Dockerfile | 1,466 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- main/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-apigateway, @aws-cdk/aws-batch, @aws-cdk/aws-cloudformation, @aws-cdk/aws-codebuild, @aws-cdk/aws-dynamodb, @aws-cdk/aws-ec2, @aws-cdk/aws-fsx, @aws-cdk/aws-lambda, @aws-cdk/aws-sagemaker, @aws-cdk/aws-sqs, @aws-cdk/aws-stepfunctions, @aws-cdk/aws-stepfunctions-tasks, @aws-cdk/core, @aws-cdk/custom-resources, @types/node, aws-cdk, aws-sdk, crypto-random-string, ts-node
- cli/bioims/requirements.txt (capture: captured) — dependency clues: boto3, botocore, docutils, jmespath, numpy, pandas, python-dateutil, pytz, s3transfer, shortuuid, six, urllib3
- datasets/bbbc-021/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-cloudformation, @aws-cdk/aws-codebuild, @aws-cdk/aws-ec2, @aws-cdk/aws-lambda, @aws-cdk/core, @aws-cdk/custom-resources, @types/node, aws-cdk, aws-sdk, crypto-random-string, ts-node, typescript, uuid
- datasets/bbbc-021/scripts/requirements.txt (capture: captured) — dependency clues: boto3, botocore, docutils, jmespath, numpy, pandas, python-dateutil, pytz, s3transfer, shortuuid, six, urllib3
- main/src/artifact/package.json (capture: captured) — dependency clues: short-uuid
- main/src/embedding-compute/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 6
- Forks at capture: 2
- Last updated: 2026-01-22T00:23:58Z
- Last pushed: 2023-10-03T04:40:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/bioimage-search)
- [README](https://github.com/aws-samples/bioimage-search/blob/master/README.md)
- [Issues](https://github.com/aws-samples/bioimage-search/issues)
- [Releases](https://github.com/aws-samples/bioimage-search/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
