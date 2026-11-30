# aws-solutions/innovation-sandbox-on-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/innovation-sandbox-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T02:00:16+00:00

## Project purpose

**🚀 Solution Landing Page** | **🚧 Feature request** | **🐛 Bug Report**

## Why this project is used

Innovation Sandbox on AWS enables cloud administrators to automate the management of temporary sandbox environments by implementing service control policies, spend controls, and account recycling mechanisms.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Smithy, Shell, Python, JavaScript, Dockerfile, SCSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @amzn/innovation-sandbox-layer-dependencies, @aws-crypto/sha256-js, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-scheduler, @aws-sdk/core, @aws-sdk/credential-provider-node, @aws-sdk/types, @aws-smithy/server-common, @aws/aws-distro-opentelemetry-node-autoinstrumentation, @opentelemetry/api, @opentelemetry/exporter-metrics-otlp-http, @opentelemetry/exporter-trace-otlp-http, @opentelemetry/resources, @opentelemetry/sdk-metrics, @opentelemetry/sdk-trace-base, @opentelemetry/sdk-trace-node, @smithy/core, @smithy/fetch-http-handler, @smithy/node-http-handler, @smithy/protocol-http, @smithy/server-apigateway, @smithy/signature-v4, @smithy/types, @strands-agents/sdk, @trivago/prettier-plugin-sort-imports, @tsconfig/node20, @types/aws-lambda, @types/fs-extra, @types/http-errors, @types/js-yaml, @types/luxon, @types/node, @types/object-hash, @types/supertest, @vitest/coverage-v8, ajv, ajv-formats, aws-sdk-client-mock, aws-xray-sdk-core, bedrock-agentcore, esbuild, fs-extra, js-yaml, object-hash, prettier, prettier-plugin-organize-imports, supertest, ts-retry, tsconfig-paths, tslib, tsx, typescript, vitest, vitest-mock-extended, zocker, zod
- Build/package tools: Gradle Kotlin build file, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/frontend/src/domains/blueprints/components/forms/index.ts, source/frontend/src/mocks/handlers/index.ts, source/frontend/src/mocks/server.ts, source/lambdas/account-cleanup/durable-cleanup-orchestration/src/steps/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/innovation-sandbox-on-aws/blob/main/README.md
- README SHA: bb592f48d92e4e32e19f7e135a697377c94be600
- Manifests: package.json, source/agent-runtime/package.json, source/api-client/package.json, source/api-model/build.gradle.kts, source/api-model/package.json, source/api-server/package.json
- Sampled source files: source/frontend/src/domains/blueprints/components/forms/index.ts, source/frontend/src/mocks/handlers/index.ts, source/frontend/src/mocks/server.ts, source/lambdas/account-cleanup/durable-cleanup-orchestration/src/steps/index.ts
- Git tree state: captured
- Evidence fingerprint: 8c5a13510546d5ca81a8d140ff2e304cbc7b52c3ddc432cde82a127d9811a90c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
