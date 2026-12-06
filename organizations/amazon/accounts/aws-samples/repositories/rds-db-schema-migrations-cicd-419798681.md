# aws-samples/rds-db-schema-migrations-cicd

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/rds-db-schema-migrations-cicd](https://github.com/aws-samples/rds-db-schema-migrations-cicd)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/rds-db-schema-migrations-cicd/blob/main/README.md)
- README blob SHA: 90f640e2839eb2f7790d1657fed2cd8b3e1a072a
- README bytes captured: 7270
- README truncated at capture limit: False
- Repository ID: 419798681
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Integrating RDS databases' schema migrations in the CI/CD pipeline. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:16:17+00:00

### Short excerpt (up to 300 words)

> The CI/CD pipeline is ​ Two AWS accounts. See CONTRIBUTING for more

### README headings

- Integrating Database Schema changes in the CI/CD pipeline.
- Solution overview
- Prerequisites
- Setup
- Schema migrations with Knex.js
- Creating migration files
- Applying migrations
- Connecting to the RDS Database in the private VPC from a local machine
- SSH over Session Manager
- grap your public key, typically found in: ~/.ssh/id_rsa.pub
- Connect to the Instance using Session Manager in AWS Console and add the authorized key from above:
- Cleanup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> The CI/CD pipeline is

### Technology and requirements: Prerequisites

> ​ Two AWS accounts.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 14,780 |
| Shell | 2,883 |
| JavaScript | 1,012 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/aws-codecommit, @aws-cdk/aws-codepipeline, @aws-cdk/aws-ec2, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-nodejs, @aws-cdk/aws-rds, @aws-cdk/core, @aws-cdk/pipelines, @types/aws-lambda, @types/node, aws-cdk, aws-sdk, knex, lambda, pg, source-map-support, ts-node, typescript
- lib/lambda/package.json (capture: captured) — dependency clues: knex, pg

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 33
- Forks at capture: 13
- Last updated: 2026-10-06T13:04:27Z
- Last pushed: 2026-04-03T18:28:18Z
- Topics: aws-codepipeline, aws-lambda, cdk, knexjs, postgresql, rds-aurora

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/rds-db-schema-migrations-cicd)
- [README](https://github.com/aws-samples/rds-db-schema-migrations-cicd/blob/main/README.md)
- [Issues](https://github.com/aws-samples/rds-db-schema-migrations-cicd/issues)
- [Releases](https://github.com/aws-samples/rds-db-schema-migrations-cicd/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
