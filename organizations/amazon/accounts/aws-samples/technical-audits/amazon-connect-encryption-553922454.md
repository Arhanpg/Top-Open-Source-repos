# aws-samples/amazon-connect-encryption

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-encryption
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:25:48+00:00

## Project purpose

This sample project demonstrates how to encrypt sensitive data such as PCI and PII collected through Amazon Connect and an Amazon Lex conversational bot. Included in this CDK-based project are:

## Why this project is used

This sample project demonstrates how to encrypt sensitive data such as PCI and PII collected through Amazon Connect and an Amazon Lex conversational bot. Included in this CDK-based project are:

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-crypto/client-node, @aws-sdk/client-lex-model-building-service, @types/jest, @types/lodash, @types/luxon, @types/node, @types/node-fetch, aws-cdk, aws-cdk-lib, constructs, exponential-backoff, fs-extra, jest, rmdir-cli, shelljs, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/app.ts, src/stack-core/lambdas/assemble-lex-bot/index.ts, src/stack-core/lambdas/decrypt/index.ts, src/stack-core/lambdas/encrypt/index.ts

## Setup and usage

- Getting Started: 1. Clone the project source files from the GitHub repository
- Getting Started: 1. From the command line, cd to the project's root directory
- Getting Started: 1. Run npm run build to transpile TypeScript to JavaScript and packages code and its dependencies before deploying to AWS
- Getting Started: 1. Run cdk deploy CoreStack
- Getting Started: 1. Create an Amazon Connect instance if one is not already available
- Getting Started: 1. From the AWS Amazon Connect console, select the target Connect instance and click on the Contact Flows option
- Getting Started: 1. Associate the secure_LexInput bot to the Connect instance
- Getting Started: 1. Log into the Amazon Connect Administrative Console and create a new contact flow called Secure_Lex_Input by importing this file

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-encryption/blob/main/README.md
- README SHA: 5c977a34b60fe8aa02776f41a2e648aa35bab199
- Manifests: package.json
- Sampled source files: src/app.ts, src/stack-core/lambdas/assemble-lex-bot/index.ts, src/stack-core/lambdas/decrypt/index.ts, src/stack-core/lambdas/encrypt/index.ts
- Git tree state: captured
- Evidence fingerprint: 24befb74185df22fcaa04c7294c0dbf85d1da45e1c1ac0f744942a035d2f5277

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
