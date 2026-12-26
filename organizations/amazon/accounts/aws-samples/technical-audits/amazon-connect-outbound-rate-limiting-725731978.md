# aws-samples/amazon-connect-outbound-rate-limiting

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-outbound-rate-limiting
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:31:23+00:00

## Project purpose

This repository contains an example of how to implement an outbound rate limting pattern with Amazon Connect. To comply with various telephony regulations, organizations performing larger volumes of outbound calling must implemement patterns to prevent repeat calls to customer endpoints, and from the same outbound caller ID.

## Why this project is used

Implement outbound rate limiting with Amazon Connect to comply with local telecom regulations

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-connect, @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @types/aws-lambda, @types/node, aws-cdk, aws-cdk-lib, aws-lambda, constructs, esbuild, source-map-support, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/rate-limiter/index.ts, lib/connect-outbound-rate-limiting-stack.ts, bin/connect-outbound-rate-limiting.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-outbound-rate-limiting/blob/main/README.md
- README SHA: c599430d46e8c8cd4da6fc1d834b005e766862b1
- Manifests: package.json, lib/rate-limiter/package.json
- Sampled source files: lib/rate-limiter/index.ts, lib/connect-outbound-rate-limiting-stack.ts, bin/connect-outbound-rate-limiting.ts
- Git tree state: captured
- Evidence fingerprint: 2a58ec9cd9ac11ab399ac99e8ea3622faca1c56e3d89e3a411051a9bd7180339

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
