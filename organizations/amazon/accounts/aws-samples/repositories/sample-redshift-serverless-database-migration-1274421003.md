# aws-samples/sample-redshift-serverless-database-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-redshift-serverless-database-migration](https://github.com/aws-samples/sample-redshift-serverless-database-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-redshift-serverless-database-migration/blob/main/README.md)
- README blob SHA: 1e5b524b7d8a37e6063a51a0d8e88d0d54c552f7
- README bytes captured: 32895
- README truncated at capture limit: False
- Repository ID: 1274421003
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:11:11+00:00

### Short excerpt (up to 300 words)

> This migration solution provides: ✅ **Schema Migration**: Tables, ┌─────────────────────┐ │ CloudFormation │ The secrets stored in aws ssm put-parameter \

### README headings

- Migrate Tenants Between Redshift Clusters and Redshift Serverless Workgroups
- Overview
- Purpose
- Key Features
- Intended Audience
- Credential Requirements
- Architecture
- High-Level Architecture
- Components
- Workflow Execution
- Prerequisites
- AWS Account Requirements
- IAM Permissions for Deploying User
- Create the IAM policy
- Attach to your IAM user or role
- Network Requirements
- Redshift Requirements
- Deployment
- Step 1: Pre-Deployment Setup
- 1.1 Create S3 Gateway Endpoint (if not exists)
- Via AWS Console
- Via AWS CLI
- 1.2 Create Secrets Manager Secrets
- Source cluster/workgroup secret
- Target cluster/workgroup secret (Producer)
- Consumer secret (optional, for reader users)
- 1.3 Create SSM Parameters
- VPC ID
- Private Subnets (comma-separated)
- Security Group ID

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Purpose

> This migration solution provides:

### Features and capabilities: Key Features

> ✅ **Schema Migration**: Tables,

### Architecture and design: Components

> ┌─────────────────────┐ │ CloudFormation │

### Technology and requirements: Credential Requirements

> The secrets stored in

### Limitations and security: Security Group ID

> aws ssm put-parameter \

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 144,767 |
| Python | 51,767 |
| PLpgSQL | 12,123 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, psycopg2-binary

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-19T14:02:47Z
- Last pushed: 2026-06-19T14:02:42Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-redshift-serverless-database-migration)
- [README](https://github.com/aws-samples/sample-redshift-serverless-database-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-redshift-serverless-database-migration/issues)
- [Releases](https://github.com/aws-samples/sample-redshift-serverless-database-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
