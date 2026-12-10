# aws-samples/sample-multitenant-database-recovery

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multitenant-database-recovery](https://github.com/aws-samples/sample-multitenant-database-recovery)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multitenant-database-recovery/blob/main/README.md)
- README blob SHA: bb551a4815c424dcb9d589ac6db7e3f9a422fd39
- README bytes captured: 20803
- README truncated at capture limit: False
- Repository ID: 1008488082
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:11:01+00:00

### Short excerpt (up to 300 words)

> Multi-tenant applications commonly implement **Sequences**: Custom sequences for Before deploying the database-level See CONTRIBUTING for more

### README headings

- Multi-Tenant PostgreSQL Database-Level Recovery on AWS
- Overview
- Solution Approach
- Architecture
- High-Level Components
- Core AWS Services
- AWS Step Functions Workflow
- What the Solution Deploys
- AWS Infrastructure
- Supported Database Types
- Multi-Tenant Database Structure
- Database and Schema Organization
- Table Structure per Schema
- Advanced PostgreSQL Features
- Post-Restoration Schema Management
- Deploy the Solution
- Prerequisites
- Deployment Steps
- To Launch a Restoration
- Solution Cost
- Deployed Infrastructure Cost
- Cost per Restoration
- Cleanup
- Possible Improvements
- Multi-Engine Database Support
- Enhanced Notification System
- Table-Level Granularity
- DMS Serverless Integration
- Automated Data Validation
- Intelligent Rollback System

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Multi-tenant applications commonly implement

### Features and capabilities: Advanced PostgreSQL Features

> **Sequences**: Custom sequences for

### Technology and requirements: Prerequisites

> Before deploying the database-level

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 86,082 |
| Shell | 25,392 |
| PLpgSQL | 13,946 |
| JavaScript | 8,888 |
| Dockerfile | 2,879 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @eslint/js, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, eslint, jest, prettier, ts-jest, ts-node, typescript, typescript-eslint
- lib/containers/ddl-apply/Dockerfile (capture: captured)
- lib/containers/ddl-apply/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @aws-sdk/client-sfn, pg
- lib/containers/ddl-extraction/Dockerfile (capture: captured)
- lib/lambda/create-secret/package.json (capture: captured) — dependency clues: @aws-sdk/client-rds, @aws-sdk/client-secrets-manager
- lib/lambda/init-database/package.json (capture: captured) — dependency clues: @aws-sdk/client-secrets-manager, @types/aws-lambda, @types/pg, aws-lambda, mysql2, pg

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-05-18T08:16:03Z
- Last pushed: 2025-07-05T12:49:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multitenant-database-recovery)
- [README](https://github.com/aws-samples/sample-multitenant-database-recovery/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multitenant-database-recovery/issues)
- [Releases](https://github.com/aws-samples/sample-multitenant-database-recovery/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
