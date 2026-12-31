# awslabs/cognito-at-edge

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cognito-at-edge
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:41:53+00:00

## Project purpose

_Cognito authentication made easy to protect your website with CloudFront and Lambda@Edge._

## Why this project is used

Serverless authentication solution to protect your website or Amplify application

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudformation, @aws-sdk/client-cloudfront, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-lambda, @aws-sdk/client-ssm, @eslint/js, @playwright/test, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-jwt-verify, axios, constructs, esbuild, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-jest, globals, husky, jest, jiti, lint-staged, pino, prettier, ts-jest, ts-node, typescript, typescript-eslint
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, integration-tests/playwright/fixtures/index.ts, integration-tests/cdk/lib/CiRoleStack.ts, integration-tests/cdk/lib/environment.ts

## Setup and usage

- Usage: To use the package, you must create a Lambda@Edge function and associate it with the CloudFront distribution's _viewer request_ events.
- Usage: Within your Lambda@Edge function, you can import and use the Authenticator class as shown here:
- Usage: const { Authenticator } = require('cognito-at-edge');
- Usage: const authenticator = new Authenticator({
- Usage: // Replace these parameter values with those of your own environment
- Usage: region: 'us-east-1', // user pool region
- Usage: userPoolId: 'us-east-1_tyo1a1FHH', // user pool ID
- Usage: userPoolAppId: '63gcbm2jmskokurt5ku9fhejc6', // user pool app client ID

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/cognito-at-edge/blob/main/README.md
- README SHA: cd29c8f9441a95a71eacb478b8ddcb8acdaa5fa0
- Manifests: package.json
- Sampled source files: src/index.ts, integration-tests/playwright/fixtures/index.ts, integration-tests/cdk/lib/CiRoleStack.ts, integration-tests/cdk/lib/environment.ts
- Git tree state: captured
- Evidence fingerprint: 1c536c379f067dc10d4c2fa85521e0d28f0f08e8ce3bdf10739df760073479f9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
