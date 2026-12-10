# aws-samples/sample-rds-lambda-s3vector-integration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-lambda-s3vector-integration](https://github.com/aws-samples/sample-rds-lambda-s3vector-integration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-lambda-s3vector-integration/blob/main/README.md)
- README blob SHA: 33a167513d422b67c3100d08ae9c5964ce356d0a
- README bytes captured: 23680
- README truncated at capture limit: False
- Repository ID: 1140208171
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS Blog Post - Query Billion-Scale Vectors with SQL: Integrating Amazon S3 Vectors and Aurora PostgreSQL

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:00:23+00:00

### Short excerpt (up to 300 words)

> This sample demonstrates how Connect to your Aurora The sample solution consists **⚠️ IMPORTANT**: This sample **Encryption**: Enable encryption-in-transit for

### README headings

- Query Billion-Scale Vectors with SQL: Integrating Amazon S3 Vectors and Aurora PostgreSQL
- Overview
- Architecture
- How It Works
- Project Structure
- Setup
- Prerequisites
- 1. Deploying Infrastructure with CloudFormation
- Option A: Deploying using AWS CLI
- Navigate to CloudFormation directory
- Create parameters file from example
- Edit parameters.json with your Aurora cluster details:
- - AuroraClusterArn: Full Amazon Resource Name (ARN) of your Aurora cluster (find in RDS Console > Configuration tab)
- - VpcId: VPC ID where Aurora cluster is deployed (find in RDS Console > Connectivity & security tab)
- - SubnetIds: Comma-separated subnet IDs used by Aurora cluster (find in RDS Console > Subnet groups)
- - ResourcePrefix: Prefix for naming resources (default: s3vl)
- - LambdaTimeout: Lambda timeout in seconds (default: 10 for demonstration)
- - LambdaMemorySize: Lambda memory in MB (default: 128 for demonstration)
- Alternatively, use the sample file with detailed comments:
- cp parameters-example.json parameters.json
- Deploy the stack
- Monitor deployment progress
- Option B: Deploying using AWS Console
- 2. Associating Aurora Cluster with Lambda Role
- Option A: Using AWS CLI
- Get the command from CloudFormation outputs
- Execute the returned command (sample):
- Option B: Using AWS Console
- 3. Updating Lambda Function Code
- Option A: Using AWS CLI

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This sample demonstrates how

### Getting started and usage: 4. Installing PostgreSQL Extension

> Connect to your Aurora

### Architecture and design: Architecture

> The sample solution consists

### Technology and requirements: Prerequisites

> **⚠️ IMPORTANT**: This sample

### Limitations and security: Security Best Practices

> **Encryption**: Enable encryption-in-transit for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| PLpgSQL | 38,984 |
| Python | 27,415 |
| PowerShell | 1,154 |
| Shell | 843 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- source/lambda/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-06-08T19:26:20Z
- Last pushed: 2026-04-20T17:35:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-lambda-s3vector-integration)
- [README](https://github.com/aws-samples/sample-rds-lambda-s3vector-integration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-lambda-s3vector-integration/issues)
- [Releases](https://github.com/aws-samples/sample-rds-lambda-s3vector-integration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
