# awslabs/aws-dynasync

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-dynasync
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:43:06+00:00

## Project purpose

AWS Dynasync allows you to create an AWS AppSync GraphQL Api and a set of Amazon DynamoDB tables with a single command. Automate the building and provisioning of a GraphQL API using a single config file with AWS AppSync and Amazon DynamoDb to store the data. The process defines the data tables and GraphQl types to be used. Then using the AWS CDK all of the tables are created, all of the queries and mutations are generated, and all of the data sources connected to have a fully functioning API.

## Why this project is used

Create an AWS AppSync GraphQL API and an Amazon DynamoDB database with a single command. Automate the building and provisioning of a GraphQL API using a single config file with AWS AppSync and Amazon DynamoDb to store the data.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-appsync-alpha, @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, typedoc, typedoc-github-wiki-theme, typedoc-plugin-markdown, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/api/index.ts, src/index.ts, src/api/schema-alpha.ts, src/api/schema.ts

## Setup and usage

- Installation: npm install aws-dynasync

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-dynasync/blob/main/.github/README.md
- README SHA: db187b15fd8cad9963a13edee18ece0cf862ff32
- Manifests: package.json
- Sampled source files: src/api/index.ts, src/index.ts, src/api/schema-alpha.ts, src/api/schema.ts
- Git tree state: captured
- Evidence fingerprint: 6f44f71181d39ca0ff606e997c8dea6c28e06564875130ef2dc821647a0e9346

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
