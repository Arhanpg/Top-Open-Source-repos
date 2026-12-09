# cdklabs/cdk-construct-connect-datalake

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-construct-connect-datalake
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:54:12+00:00

## Project purpose

Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved. SPDX-License-Identifier: Apache-2.0 -->

## Why this project is used

Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved. SPDX-License-Identifier: Apache-2.0 -->

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @aws-sdk/client-cloudformation, @aws-sdk/client-connect, @aws-sdk/client-glue, @aws-sdk/client-lakeformation, @aws-sdk/client-ram, @aws-sdk/client-sts, @aws-sdk/types, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, aws-lambda, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, prettier, projen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/handler/index.ts, src/index.ts, src/data-types.ts, src/handler/config/constants.ts

## Setup and usage

- Installation: Install the construct library in your CDK project directory:
- Installation: TypeScript/JavaScript
- Installation: npm install @cdklabs/cdk-construct-connect-datalake
- Installation: pip install cdklabs.cdk-construct-connect-datalake
- Installation: Add the following dependency to your pom.xml:
- Installation: cdk-construct-connect-datalake
- Installation: dotnet add package Cdklabs.CdkConstructConnectDatalake
- Installation: go get github.com/cdklabs/cdk-construct-connect-datalake-go/cdkconstructconnectdatalake

## Limitations and caveats

- Limitations: - **Table Naming**: Resource link tables created by this construct are named using the format {datasetId}_{dataCatalogId}
- Limitations: - **Region Support**: The construct must be deployed in the same AWS region and account as the Amazon Connect instance. For cross-account configurations, resources are created in the target account within the same region
- Limitations: - **Shared Database**: The connect_datalake_database Glue database is shared across all deployments of this construct in an account

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-construct-connect-datalake/blob/main/README.md
- README SHA: 7ea41d671b81595e30788d8f0d923240cc3be9c5
- Manifests: package.json
- Sampled source files: src/handler/index.ts, src/index.ts, src/data-types.ts, src/handler/config/constants.ts
- Git tree state: captured
- Evidence fingerprint: 7ac0c48054b3ed128b9369f716009b03129fdfc6a23201eae9b0e776ac71c945

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
