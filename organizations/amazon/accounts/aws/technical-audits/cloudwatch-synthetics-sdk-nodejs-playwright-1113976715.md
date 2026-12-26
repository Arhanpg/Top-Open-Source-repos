# aws/cloudwatch-synthetics-sdk-nodejs-playwright

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/cloudwatch-synthetics-sdk-nodejs-playwright
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:31:15+00:00

## Project purpose

TypeScript type definitions for Amazon CloudWatch Synthetics syn-nodejs-playwright-* runtime.

## Why this project is used

TypeScript type definitions for Amazon CloudWatch Synthetics syn-nodejs-playwright-* runtime.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, playwright, tsd, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/synthetics-playwright/lib/index.d.ts, packages/synthetics-playwright/test-d/index.test-d.ts

## Setup and usage

- Installation: npm install @aws/synthetics-playwright
- Usage: import { synthetics } from '@aws/synthetics-playwright';
- Usage: import { Browser, Page } from 'playwright';
- Usage: const runCanary = async () => {
- Usage: // Launch browser with default Synthetics options
- Usage: const browser: Browser = await synthetics.launch();
- Usage: // Create a new page with HAR recording
- Usage: const page: Page = await synthetics.newPage(browser);

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/cloudwatch-synthetics-sdk-nodejs-playwright/blob/main/README.md
- README SHA: 84190770c10ce7cac4602a984c5dcf601a000eff
- Manifests: package.json, packages/synthetics-playwright/package.json
- Sampled source files: packages/synthetics-playwright/lib/index.d.ts, packages/synthetics-playwright/test-d/index.test-d.ts
- Git tree state: captured
- Evidence fingerprint: 07ef1b2c136e068d14bbe68e8df3f82f89a1d2717ad5403ebf207a28d5819982

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
