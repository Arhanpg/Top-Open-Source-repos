# cdklabs/cdk-dynamo-table-viewer

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-dynamo-table-viewer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:27:11+00:00

## Project purpose

An AWS CDK construct which exposes a public HTTP endpoint which displays an HTML page with the contents of a DynamoDB table in your stack.

## Why this project is used

A CDK construct which exposes an endpoint with the contents of a DynamoDB table

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @aws-sdk/client-dynamodb, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, lambda/index.js, src/table-viewer.ts, .projenrc.ts

## Setup and usage

- Usage (TypeScript/JavaScript): $ npm i cdk-dynamo-table-viewer
- Usage (TypeScript/JavaScript): Add to your CDK stack:
- Usage (TypeScript/JavaScript): declare const cookiesTable: dynamodb.Table;
- Usage (TypeScript/JavaScript): const viewer = new TableViewer(this, 'CookiesViewer', {
- Usage (TypeScript/JavaScript): title: 'Cookie Sales', // optional
- Usage (TypeScript/JavaScript): sortBy: '-sales' // optional ("-" denotes descending order)
- Usage (TypeScript/JavaScript): - The endpoint will be available (as an deploy-time value) under viewer.endpoint.
- Usage (TypeScript/JavaScript): It will also be exported as a stack output.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-dynamo-table-viewer/blob/main/README.md
- README SHA: 2e7dda2cd015a79e8f0ac888415dab5b3f04daf3
- Manifests: package.json
- Sampled source files: src/index.ts, lambda/index.js, src/table-viewer.ts, .projenrc.ts
- Git tree state: captured
- Evidence fingerprint: 11bd50ecf46329b6663689764ec0444d64a9d723ccd5297a61d13824ea6f650c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
