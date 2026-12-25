# awslabs/aws-lambda-invoke-store

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-lambda-invoke-store
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:21:08+00:00

## Project purpose

@aws/lambda-invoke-store provides a generic, per-invocation context store for AWS Lambda Node.js Runtime Environment. It enables storing and retrieving data within the scope of a single Lambda invocation, with proper isolation between concurrent executions.

## Why this project is used

@aws/lambda-invoke-store provides a generic, per-invocation context store for AWS Lambda Node.js Runtime Environment. It enables storing and retrieving data within the scope of a single Lambda invocation, with proper isolation between concurrent executions.

## Core features

- **Invocation Isolation**: Safely store and retrieve data within a single Lambda invocation.: **Invocation Isolation**: Safely store and retrieve data within a single Lambda invocation.
  - Evidence: README.md#Features
- **Protected Lambda Context**: Built-in protection for Lambda execution metadata (requestId, traceId, W3C Trace Context, W3C Baggage): **Protected Lambda Context**: Built-in protection for Lambda execution metadata (requestId, traceId, W3C Trace Context, W3C Baggage)
  - Evidence: README.md#Features
- **Custom Data Storage**: Store any custom data within the invocation context: **Custom Data Storage**: Store any custom data within the invocation context
  - Evidence: README.md#Features
- **Async/Await Support**: Full support for asynchronous operations with context preservation: **Async/Await Support**: Full support for asynchronous operations with context preservation
  - Evidence: README.md#Features
- **Type Safety**: Complete TypeScript type definitions: **Type Safety**: Complete TypeScript type definitions
  - Evidence: README.md#Features
- **Singleton Pattern**: Ensures a single shared instance across all imports: **Singleton Pattern**: Ensures a single shared instance across all imports
  - Evidence: README.md#Features
- **Global Namespace Integration**: Integrates with the Lambda runtime global namespace: **Global Namespace Integration**: Integrates with the Lambda runtime global namespace
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @changesets/cli, @rollup/plugin-node-resolve, @rollup/plugin-typescript, @tsconfig/node18, @types/node, rollup, tslib, typescript, vitest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/test-pkg/index.js, src/invoke-store.async-context.spec.ts, src/invoke-store.benchmark.ts, src/invoke-store.concurrency.spec.ts

## Setup and usage

- Installation: npm install @aws/lambda-invoke-store
- Quick Start: > **Note**: In the AWS Lambda environment, the Runtime Interface Client (RIC) automatically initializes the InvokeStore context at the beginning of each invocation. Lambda function developers typically don't need to call InvokeStore.run() directly.
- Quick Start: import { InvokeStore } from "@aws/lambda-invoke-store";
- Quick Start: // Lambda handler with invoke store
- Quick Start: export const handler = async (event, context) => {
- Quick Start: // The RIC has already initialized the InvokeStore with requestId and X-Ray traceId
- Quick Start: // Access Lambda context data
- Quick Start: const invokeStore = await InvokeStore.getInstanceAsync();

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-lambda-invoke-store/blob/main/README.md
- README SHA: 056cf1ac0275c11ee25f1c8d6680faee09317d2f
- Manifests: package.json, scripts/test-pkg/package.json
- Sampled source files: scripts/test-pkg/index.js, src/invoke-store.async-context.spec.ts, src/invoke-store.benchmark.ts, src/invoke-store.concurrency.spec.ts
- Git tree state: captured
- Evidence fingerprint: a7effe44884276102b02cdde687910b4156dda3c6554fbb24d342189a82d77ac

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
