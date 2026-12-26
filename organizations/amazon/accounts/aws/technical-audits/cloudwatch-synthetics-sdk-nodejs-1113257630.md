# aws/cloudwatch-synthetics-sdk-nodejs

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/cloudwatch-synthetics-sdk-nodejs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:30:03+00:00

## Project purpose

TypeScript type definitions for the Amazon CloudWatch Synthetics Node.js runtime library.

## Why this project is used

TypeScript type definitions for the Amazon CloudWatch Synthetics Node.js runtime library.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: tsd, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/synthetics-core/lib/index.d.ts, packages/synthetics-core/test-d/index.test-d.ts

## Setup and usage

- Installation: npm install @aws/synthetics-core
- Usage: import { synthetics } from '@aws/synthetics-core';
- Usage: // Execute a step with custom configuration
- Usage: await synthetics.executeStep('checkHomepage', async () => {
- Usage: // Your test logic here
- Usage: includeRequestHeaders: true,
- Usage: includeResponseHeaders: true,
- Usage: restrictedHeaders: ['authorization'],

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/cloudwatch-synthetics-sdk-nodejs/blob/main/README.md
- README SHA: 92e46aafee67c4d9c3f1a499112edb08ff1c548b
- Manifests: package.json, packages/synthetics-core/package.json
- Sampled source files: packages/synthetics-core/lib/index.d.ts, packages/synthetics-core/test-d/index.test-d.ts
- Git tree state: captured
- Evidence fingerprint: 029650e93dfa6aa5187616da4afb07af3bf24247d630aa1692c2bc493fae98be

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
