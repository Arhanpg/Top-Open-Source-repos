# aws-samples/appsync-with-postgraphile-rds

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/appsync-with-postgraphile-rds](https://github.com/aws-samples/appsync-with-postgraphile-rds)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/appsync-with-postgraphile-rds/blob/main/README.md)
- README blob SHA: fe3bbd0f16e41384e8254ae3b2775527d5129cbb
- README bytes captured: 9458
- README truncated at capture limit: False
- Repository ID: 496127129
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless auto-generated GraphQL API with AWS AppSync and Postgraphile

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T20:49:10+00:00

### Short excerpt (up to 300 words)

> 0. Start by deploying Node.js ≥ 14.15.0 Git

### README headings

- Serverless auto-generated GraphQL API with AWS AppSync and PostGraphile
- Solution Overview
- Requirements
- Deploying a VPC with RDS (optional)
- Deploy the VPC
- from the top of `appsync-with-postgraphile-rds` directory
- Loading the database (optional)
- in the `vpc-with-pg` directory
- The solution
- Solution Requirements
- Deploy the solution
- from the top of `appsync-with-postgraphile-rds` directory
- from the top of `appsync-with-postgraphile-rds` directory
- in the `appsync-with-postgraphile` directory
- Configuration
- Passing settings
- Updating after a database schema change
- Cleaning up up the solution
- in the `appsync-with-postgraphile` directory
- in the `vpc-with-pg` directory

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> 0. Start by deploying

### Technology and requirements: Requirements

> Node.js ≥ 14.15.0 Git

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| PLpgSQL | 51,544 |
| TypeScript | 41,323 |
| JavaScript | 6,783 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- appsync-with-postgraphile/package.json (capture: captured) — dependency clues: @aws-cdk/aws-appsync-alpha, @graphile-contrib/pg-simplify-inflector, @graphile/pg-pubsub, @types/adm-zip, @types/aws-lambda, @types/jest, @types/node, @types/uuid, adm-zip, arg, aws-cdk, aws-cdk-lib, aws-sdk, constructs, esbuild, graphile-build, graphql, jest, pg, postgraphile
- vpc-with-pg/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-sdk, constructs, esbuild, jest, pg, source-map-support, ts-jest, ts-node, typescript
- appsync-with-postgraphile/lib/layers/pg-as-datasource-layer/nodejs/package.json (capture: captured) — dependency clues: @graphile-contrib/pg-simplify-inflector, @graphile/pg-pubsub, adm-zip, aws-sdk, constructs, graphile-build, graphql, pg, postgraphile
- vpc-with-pg/lib/layers/pg-dbschema-layer/nodejs/package.json (capture: captured) — dependency clues: aws-sdk, pg

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 49
- Forks at capture: 13
- Last updated: 2025-07-18T15:59:33Z
- Last pushed: 2024-09-15T23:41:15Z
- Topics: appsync, aws, graphql, postgresql

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/appsync-with-postgraphile-rds)
- [README](https://github.com/aws-samples/appsync-with-postgraphile-rds/blob/main/README.md)
- [Issues](https://github.com/aws-samples/appsync-with-postgraphile-rds/issues)
- [Releases](https://github.com/aws-samples/appsync-with-postgraphile-rds/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
