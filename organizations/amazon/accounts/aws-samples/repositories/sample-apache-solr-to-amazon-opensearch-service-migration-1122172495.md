# aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration](https://github.com/aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration/blob/main/README.md)
- README blob SHA: 75c03e3d52b04e67e8ed07be0b37fad85c914987
- README bytes captured: 37570
- README truncated at capture limit: False
- Repository ID: 1122172495
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:37:09+00:00

### Short excerpt (up to 300 words)

> This guide helps you cdk --version The following diagram illustrates **AWS Command Line Interface See CONTRIBUTING for more

### README headings

- Migrate Apache Solr to Amazon OpenSearch Service
- Introduction
- Architecture
- Prerequisites
- Pre-flight Checklist
- Verify AWS CLI configuration
- Verify Node.js version (should be 20.x or later)
- Verify CDK installation (should be 2.x.x)
- Verify Session Manager plugin
- Test CDK environment
- Migration Approaches
- Option 1: Automated CDK Deployment (Recommended)
- Option 2: Local Machine Setup
- Set up and deploy the Migration environment
- Bootstrap with default settings (uses current AWS profile and region)
- Or bootstrap for specific account and region
- Example: Bootstrap for account 123456789012 in us-east-1
- Quick check - just shows if CDKToolkit exists and its status
- Check CloudFormation events for detailed error messages
- If you get "SignatureDoesNotMatch: Signature expired" error during long deployments
- This happens when AWS credentials expire during deployment (typically after 30+ minutes)
- Simply retry the deployment - CDK will resume from where it left off
- If EC2 instance exists but migration code is missing (incomplete initialization)
- This can happen when deployment fails during EC2 setup
- Option 1 (Recommended): Clean redeploy for reliable setup
- Option 2 (Manual workaround): Fix the existing EC2 instance
- Connect to EC2 via SSM Session Manager and run:
- cp sample-apache-solr-to-amazon-opensearch-service-migration/migrate.toml ~/migrate.toml.backup
- sudo rm -rf sample-apache-solr-to-amazon-opensearch-service-migration
- git clone https://github.com/aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration.git

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> This guide helps you

### Getting started and usage: Verify CDK installation (should be 2.x.x)

> cdk --version

### Architecture and design: Architecture

> The following diagram illustrates

### Technology and requirements: Prerequisites

> **AWS Command Line Interface

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 92,252 |
| TypeScript | 27,750 |
| HTML | 20,878 |
| JavaScript | 841 |
| Shell | 613 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: Jinja2, boto3, coloredlogs, opensearch-py, pysolr, pytest, requests, requests_aws4auth, toml, xmltodict
- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/js-yaml, @types/node, aws-cdk, aws-cdk-lib, constructs, dotenv, jest, js-yaml, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-02-09T03:52:20Z
- Last pushed: 2026-09-13T11:18:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration)
- [README](https://github.com/aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration/issues)
- [Releases](https://github.com/aws-samples/sample-apache-solr-to-amazon-opensearch-service-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
