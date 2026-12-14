# aws-samples/active-active-cache

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/active-active-cache
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-14T09:27:08+00:00

## Project purpose

This solution implements an active-active cache across 2 AWS regions, using ElastiCache for Redis.This solution is automated with CDK and SAM. I described even the architecture below as code! It uses SNS and SQS to increase resilience.

## Why this project is used

This solution implements an active-active cache across 2 AWS regions, using ElastiCache for Redis.This solution is automated with CDK and SAM. I described even the architecture below as code! It uses SNS and SQS to increase resilience.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Makefile, Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudwatch, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, constructs, esbuild, eslint, eslint-config-prettier, eslint-plugin-prettier, jest, prettier, redis, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: repeater/src/app.py, cacher/loader/app.ts, elasticache_query/query/app.ts, loader/loader/app.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/active-active-cache/blob/main/README.md
- README SHA: a99bb9ac013a2f69bb1c30f5efa6f3f960bd40af
- Manifests: makefile, package.json, architecture/makefile, solution/package.json, cacher/loader/package.json, elasticache_query/query/package.json
- Sampled source files: repeater/src/app.py, cacher/loader/app.ts, elasticache_query/query/app.ts, loader/loader/app.ts
- Git tree state: captured
- Evidence fingerprint: a56de587bcd039016b83f1afc3dc4c6e316e1ad5df76d5a1fcd37a1344ca58ef

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
