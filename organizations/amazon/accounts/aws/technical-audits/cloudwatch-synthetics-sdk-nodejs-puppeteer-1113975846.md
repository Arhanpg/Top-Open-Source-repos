# aws/cloudwatch-synthetics-sdk-nodejs-puppeteer

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/cloudwatch-synthetics-sdk-nodejs-puppeteer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:32:28+00:00

## Project purpose

TypeScript type definitions for Amazon CloudWatch Synthetics syn-nodejs-puppeteer-* runtime.

## Why this project is used

TypeScript type definitions for Amazon CloudWatch Synthetics syn-nodejs-puppeteer-* runtime.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws/synthetics-link, @types/node, puppeteer-core, tsd, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/synthetics-broken-link-checker-report/lib/index.d.ts, packages/synthetics-link/lib/index.d.ts, packages/synthetics-log-helper/lib/index.d.ts, packages/synthetics-logger/lib/index.d.ts

## Setup and usage

- Installation: Install the core package:
- Installation: npm install @aws/synthetics-puppeteer
- Installation: Or install specific packages as needed:
- Installation: npm install @aws/synthetics-link
- Installation: npm install @aws/synthetics-logger
- Usage: import { synthetics } from '@aws/synthetics-puppeteer';
- Usage: const runCanary = async () => {
- Usage: await synthetics.launch();

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/cloudwatch-synthetics-sdk-nodejs-puppeteer/blob/main/README.md
- README SHA: 77c271b19726f87e955956d6fcde9c896550943d
- Manifests: package.json, packages/synthetics-broken-link-checker-report/package.json, packages/synthetics-link/package.json, packages/synthetics-log-helper/package.json, packages/synthetics-logger/package.json, packages/synthetics-puppeteer/package.json
- Sampled source files: packages/synthetics-broken-link-checker-report/lib/index.d.ts, packages/synthetics-link/lib/index.d.ts, packages/synthetics-log-helper/lib/index.d.ts, packages/synthetics-logger/lib/index.d.ts
- Git tree state: captured
- Evidence fingerprint: 0059300f7ea45a68ffe15e2f0e07ca748a2b9d54ef066e513359f7ddbca91784

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
