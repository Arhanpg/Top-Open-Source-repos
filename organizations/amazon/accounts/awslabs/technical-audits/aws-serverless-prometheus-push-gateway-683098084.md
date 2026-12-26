# awslabs/aws-serverless-prometheus-push-gateway

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-serverless-prometheus-push-gateway
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:13:31+00:00

## Project purpose

AWS Serverless Prometheus Push Gateway enables you to push metrics into Prometheus from any source without modifying your application or running an always-on service for Prometheus to scrape. It includes an AWS CDK construct library that deploys an AWS Lambda function using the Amazon Distribution for OpenTelemetry ( ADOT) extension layer and connects it with an Amazon SQS queue and an Amazon Managed Service for Prometheus (AMP) workspace.

## Why this project is used

AWS Serverless Prometheus Push Gateway enables you to push metrics into Prometheus from any source without modifying your application or running an always-on service for Prometheus to scrape.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-prototyping-sdk/nx-monorepo, @commitlint/cli, @commitlint/config-conventional, @opentelemetry/api, @opentelemetry/core, @opentelemetry/exporter-metrics-otlp-proto, @opentelemetry/resources, @opentelemetry/sdk-metrics, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdk-nag, commitizen, constructs, cz-conventional-changelog, esbuild, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, loglevel, npm-check-updates, nx, prettier, projen, syncpack, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aws-serverless-prometheus-push-gateway/src/index.ts, cdk/src/index.ts, aws-serverless-prometheus-push-gateway/src/metrics.ts, cdk/src/prometheus-lambda-push.ts

## Setup and usage

- Usage: This construct creates a Lambda that can be invoked with single events or by SQS with batches. API
- Usage: See example/ for a sample CDK app that implements this construct.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-serverless-prometheus-push-gateway/blob/main/README.md
- README SHA: 01eddaa66f25a2e53dc17ff4c6d7448d60385271
- Manifests: package.json, aws-serverless-prometheus-push-gateway/package.json, cdk/package.json
- Sampled source files: aws-serverless-prometheus-push-gateway/src/index.ts, cdk/src/index.ts, aws-serverless-prometheus-push-gateway/src/metrics.ts, cdk/src/prometheus-lambda-push.ts
- Git tree state: captured
- Evidence fingerprint: 07fb91230ba6572afdb078f92bd2b5d900ed57b08cff8e24d9c5844e21b5e6ab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
