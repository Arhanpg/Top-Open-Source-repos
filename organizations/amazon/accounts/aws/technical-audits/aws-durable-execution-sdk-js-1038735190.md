# aws/aws-durable-execution-sdk-js

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-durable-execution-sdk-js
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:38:40+00:00

## Project purpose

---

## Why this project is used

Lambda durable functions SDK, Testing SDK and fully functional examples

## Core features

- **Durable Execution** – Automatically persists state and resumes from checkpoints after failures: **Durable Execution** – Automatically persists state and resumes from checkpoints after failures
  - Evidence: README.md#✨ Key Features
- **Automatic Retries** – Configurable retry strategies with exponential backoff and jitter: **Automatic Retries** – Configurable retry strategies with exponential backoff and jitter
  - Evidence: README.md#✨ Key Features
- **Workflow Orchestration** – Compose complex workflows with steps, child contexts, and parallel execution: **Workflow Orchestration** – Compose complex workflows with steps, child contexts, and parallel execution
  - Evidence: README.md#✨ Key Features
- **External Integration** – Wait for callbacks from external systems (human-in-the-loop, webhooks): **External Integration** – Wait for callbacks from external systems (human-in-the-loop, webhooks)
  - Evidence: README.md#✨ Key Features
- **Batch Operations** – Process arrays with concurrency control and completion policies: **Batch Operations** – Process arrays with concurrency control and completion policies
  - Evidence: README.md#✨ Key Features
- **Cost Efficient** – Pay only for active compute time; waits suspend without charges: **Cost Efficient** – Pay only for active compute time; waits suspend without charges
  - Evidence: README.md#✨ Key Features
- **Type Safety** – Full TypeScript support with comprehensive type definitions: **Type Safety** – Full TypeScript support with comprehensive type definitions
  - Evidence: README.md#✨ Key Features
- **Local Testing** – Run durable functions in unit tests with time skipping, no AWS deployment needed: **Local Testing** – Run durable functions in unit tests with time skipping, no AWS deployment needed
  - Evidence: README.md#✨ Key Features
- **Observability** – OpenTelemetry traces and Durable Execution Telemetry records for every execution: **Observability** – OpenTelemetry traces and Durable Execution Telemetry records for every execution
  - Evidence: README.md#✨ Key Features
- **Replay Safety Checks** – ESLint rules that flag non-deterministic code outside steps and other mistakes that break replay: **Replay Safety Checks** – ESLint rules that flag non-deterministic code outside steps and other mistakes that break replay
  - Evidence: README.md#✨ Key Features

## Technology stack

- Languages: TypeScript, JavaScript, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-lambda, @aws-sdk/client-lambda-microvms, @aws/durable-execution-sdk-js, @aws/durable-execution-sdk-js-otel, @aws/durable-execution-sdk-js-telemetry-exporter, @biomejs/biome, @opentelemetry/api, @rollup/plugin-commonjs, @rollup/plugin-esm-shim, @rollup/plugin-json, @rollup/plugin-node-resolve, @rollup/plugin-typescript, @tsconfig/node20, @types/argparse, @types/aws-lambda, @types/node, @typescript-eslint/parser, @typescript/native, @vitest/coverage-v8, argparse, concurrently, dotenv, esbuild, eslint, husky, lint-staged, rollup, rollup-plugin-node-externals, ts-node, tslib, tsx, typescript, vitest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/aws-durable-execution-sdk-js-compute-worker/src/agentcore/index.ts, packages/aws-durable-execution-sdk-js-compute-worker/src/index.ts, packages/aws-durable-execution-sdk-js-compute-worker/src/microvm/index.ts, packages/aws-durable-execution-sdk-js-eslint-plugin/src/index.ts

## Setup and usage

- Installation: npm install @aws/durable-execution-sdk-js

## Limitations and caveats

- 🔒 Security: See CONTRIBUTING for information about reporting security issues.

## Evidence and provenance

- README: https://github.com/aws/aws-durable-execution-sdk-js/blob/main/README.md
- README SHA: d5c4411951f04aa3c8fdb470be23a1990eeb5ae1
- Manifests: package.json, packages/aws-durable-execution-sdk-js-compute-worker/package.json, packages/aws-durable-execution-sdk-js-conformance-tests-otel/package.json, packages/aws-durable-execution-sdk-js-conformance-tests-telemetry/package.json, packages/aws-durable-execution-sdk-js-conformance-tests/package.json, packages/aws-durable-execution-sdk-js-eslint-plugin/package.json
- Sampled source files: packages/aws-durable-execution-sdk-js-compute-worker/src/agentcore/index.ts, packages/aws-durable-execution-sdk-js-compute-worker/src/index.ts, packages/aws-durable-execution-sdk-js-compute-worker/src/microvm/index.ts, packages/aws-durable-execution-sdk-js-eslint-plugin/src/index.ts
- Git tree state: captured
- Evidence fingerprint: b014901af47daad6f9878135028ad6828751d78289c669735bca8721906695fc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
