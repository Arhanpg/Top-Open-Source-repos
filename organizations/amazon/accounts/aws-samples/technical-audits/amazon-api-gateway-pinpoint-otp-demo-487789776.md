# aws-samples/amazon-api-gateway-pinpoint-otp-demo

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-api-gateway-pinpoint-otp-demo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:50:37+00:00

## Project purpose

This application demonstrates how you can leverage Amazon Pinpoint's One Time Password (OTP) feature, to authenticate Amazon API Gateway requests. It uses a Lambda Authorizer to authenticate incoming requests, and calls the SendOTPMessage and VerifyOTPMessage APIs in Amazon Pinpoint to validate OTPs and exchange the verification for an API key.

## Why this project is used

This application demonstrates how you can leverage Amazon Pinpoint's One Time Password (OTP) feature, to authenticate Amazon API Gateway requests.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/authorizer.js, src/get.js, src/login.js, src/verify.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-api-gateway-pinpoint-otp-demo/blob/main/README.md
- README SHA: 4a9a060531f5552c604c1e28c732657e06a2456a
- Manifests: package.json
- Sampled source files: src/authorizer.js, src/get.js, src/login.js, src/verify.js
- Git tree state: captured
- Evidence fingerprint: d5f6de08eb8c1485f296a46a7f7a2850244ad8e0a8d0005eee9bab86a7720d82

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
