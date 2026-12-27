# aws/fiat-extension-for-x402

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/fiat-extension-for-x402
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:58:53+00:00

## Project purpose

Accept fiat payments for HTTP APIs through the x402 protocol with **AWS Marketplace Agentic Commerce**.

## Why this project is used

AWS Marketplace Agentic Commerce payment schemes for the x402 protocol (TypeScript)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @arethetypeswrong/cli, @aws-sdk/client-kms, @aws-sdk/types, @eslint/js, @types/express, @types/node, @vitest/coverage-v8, @x402/core, @x402/express, eslint, express, jose, prettier, publint, tsup, tsx, typescript, typescript-eslint, vitest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/agentic-commerce/exact/index.ts, src/agentic-commerce/exact/server.ts, src/agentic-commerce/index.ts, src/dpop/index.ts

## Setup and usage

- Quick start (Express): import express from 'express';
- Quick start (Express): import { paymentMiddleware } from '@x402/express';
- Quick start (Express): import { x402Facilitator } from '@x402/core/facilitator';
- Quick start (Express): import { x402ResourceServer } from '@x402/core/server';
- Quick start (Express): AgenticCommerceVerifier,
- Quick start (Express): ExactAgenticCommerceFacilitatorScheme,
- Quick start (Express): InProcessFacilitatorClient,
- Quick start (Express): registerExactAgenticCommerceServer,

## Limitations and caveats

- Security notes: - Keep private keys out of source control and out of images. Prefer KmsQuoteSigner; otherwise load
- Security notes: the PEM from a mounted file or a secrets manager at startup.
- Security notes: - The verifier only trusts the seller key you configure. It never fetches a key from the quote's
- Security notes: iss or from any URL in a token.
- Security notes: - Payment-token and quote signatures are limited to ALLOWED_ALGORITHMS (RS256, ES256, ES384,
- Security notes: ES512). The list is frozen. DPoP proofs may also use PS256; none and HMAC are always refused.
- Security notes: - Use HTTPS for the seller URL and every JWKS URL.
- Security notes: - Accept each payment once: verification is stateless, so record the payment_id claim of each

## Evidence and provenance

- README: https://github.com/aws/fiat-extension-for-x402/blob/main/README.md
- README SHA: 5a94b6e1ddf67cf1f357bbf7c2c43cdcc79856d2
- Manifests: package.json
- Sampled source files: src/agentic-commerce/exact/index.ts, src/agentic-commerce/exact/server.ts, src/agentic-commerce/index.ts, src/dpop/index.ts
- Git tree state: captured
- Evidence fingerprint: 29994728a0f1473bd7a93d6c5f746f657f53d12027d5942b3ae73d93656d7397

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
