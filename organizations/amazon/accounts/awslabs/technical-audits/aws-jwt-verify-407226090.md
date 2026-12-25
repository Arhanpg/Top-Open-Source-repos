# awslabs/aws-jwt-verify

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-jwt-verify
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:12:44+00:00

## Project purpose

**JavaScript** library for **verifying** JWTs signed by **Amazon Cognito**, **Application Load Balancer**, and any **OIDC-compatible IDP**.

## Why this project is used

JS library for verifying JWTs signed by Amazon Cognito, and any OIDC-compatible IDP that signs JWTs with RS256, RS384, RS512, ES256, ES384, ES512, Ed25519 and Ed448

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell, HTML, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cognito-identity-provider, @cypress/webpack-preprocessor, @eslint/compat, @eslint/eslintrc, @eslint/js, @rollup/plugin-node-resolve, @tsconfig/node16, @types/jest, @types/jsdom, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, cdk-nag, constructs, cypress, dotenv, eslint, eslint-plugin-security, globals, jest, jest-junit, jsdom, nock, prettier, source-map-support, ts-jest, ts-loader, ts-node, typescript, vite
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/alb-cache.ts, src/alb-verifier.ts, src/assert.ts

## Setup and usage

- Installation: npm install aws-jwt-verify
- Installation: This library can be used with Node.js 18 or higher. If used with TypeScript, TypeScript 4 or higher is required.
- Installation: This library can also be used in Web browsers.
- Intended Usage: This library was specifically designed to be easy to use in:
- Intended Usage: - API Gateway Lambda authorizers
- Intended Usage: - AppSync Lambda authorizers
- Intended Usage: - CloudFront Lambda@Edge
- Intended Usage: - Node.js APIs, e.g. running in AWS Fargate, that need to verify incoming JWTs

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-jwt-verify/blob/main/README.md
- README SHA: 02f42d833ee9aa900dab40f0b64f3a393baa184a
- Manifests: package.json, tests/cognito/package.json, tests/import-tests/package.json, tests/installation-and-basic-usage/package.json, tests/vite-app/package.json, tests/vite-app/util/package.json
- Sampled source files: src/index.ts, src/alb-cache.ts, src/alb-verifier.ts, src/assert.ts
- Git tree state: captured
- Evidence fingerprint: e71fabe151df260480581c34115f10db6bf328d2d75469d6a914dbbad5fea3a9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
