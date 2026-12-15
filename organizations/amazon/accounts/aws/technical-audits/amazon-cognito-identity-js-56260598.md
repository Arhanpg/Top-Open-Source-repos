# aws/amazon-cognito-identity-js

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-cognito-identity-js
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-15T09:40:27+00:00

## Project purpose

Amazon Cognito Identity SDK for JavaScript. Authenticate users against an Amazon Cognito user pool from a browser, a server, or an edge runtime.

## Why this project is used

Amazon Cognito Identity SDK for JavaScript

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-crypto/sha256-js, @changesets/changelog-github, @changesets/cli, @eslint/js, @playwright/test, @types/jest, @types/node, amazon-cognito-identity-js, aws-jwt-verify, buffer, esbuild, eslint, express, express-rate-limit, jest, next, react, react-dom, ts-jest, tsup, typescript, typescript-eslint, vite
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/browser/index.ts, src/index.ts, src/passkey/index.ts, src/server/index.ts

## Setup and usage

- Quick start: import { CognitoAuth } from 'amazon-cognito-identity-js';
- Quick start: const auth = new CognitoAuth({
- Quick start: userPoolId: 'us-east-1_abcdefghi',
- Quick start: clientId: '1h57kf5cpq17m0eml12EXAMPLE',
- Quick start: password: 'Correct-Horse-1',
- Quick start: options: { userAttributes: { email: 'alice@example.com' } },
- Quick start: // Cognito emails a code. The user types it in.
- Quick start: await auth.confirmSignUp({ username: 'alice', confirmationCode: '123456' });

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/amazon-cognito-identity-js/blob/main/README.md
- README SHA: dd7ce328496371f391c5ca16be6296b14ef1cc05
- Manifests: package.json, apps/browser/package.json, apps/server/package.json, examples/browser/package.json, examples/express/package.json, examples/node/package.json
- Sampled source files: src/browser/index.ts, src/index.ts, src/passkey/index.ts, src/server/index.ts
- Git tree state: captured
- Evidence fingerprint: 5c0a2ccdefd749ca30790a2721875f2490fa8cf6d644cb508fbf04f9019b64fb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
