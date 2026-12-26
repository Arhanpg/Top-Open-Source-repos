# aws-samples/amazon-connect-scim-user-management

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-scim-user-management
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:36:11+00:00

## Project purpose

The solution is recommened to be used in conjunction with an Amazon Connect instance deployed with SAML authentication to manage users and security profiles that is integrated with an identity provider’s System for Cross-domain Identity Management (SCIM) application. We will also walk through additional guardrails you need to implement to ensure this solution controls CRUD of users and associated permissions within the Amazon Connect instance.

## Why this project is used

The solution is recommened to be used in conjunction with an Amazon Connect instance deployed with SAML authentication to manage users and security profiles that is integrated with an identity provider’s System for Cross-domain Identity Management (SCIM) application. We will also walk through additional guardrails you need to implement to ensure this solution controls CRUD of users and associated permissions within the Amazon Connect instance.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, HCL, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk_source/lib/connect_user_management.ts, cdk_source/bin/cdk_source.ts, cdk_source/jest.config.js, cdk_source/lambdas/custom_resource/api_token.py

## Setup and usage

No setup information established.

## Limitations and caveats

- A note if you run a directory-level security scan: Scanners that walk directories tend to skip modules/ and providers/, because those are the names of the caches terraform init creates under .terraform/. This repository keeps its real Terraform source in Terraform/modules/, so a directory-level scan silently covers seven fewer files than you would expect — including swaggerconnect.json, which defin
- A note if you run a directory-level security scan: The Python tests run against an in-memory Amazon Connect fake rather than mocking boto3 calls in order. The fake deliberately models the SearchUsers index lag: with an instantly-consistent fake, a handler that reads membership back through SearchUsers immediately after a write passes its tests and reports empty membership in production.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-scim-user-management/blob/main/README.md
- README SHA: cd25d2bea227dacd908e94dac6ee9416ca67037f
- Manifests: pyproject.toml, cdk_source/package.json
- Sampled source files: cdk_source/lib/connect_user_management.ts, cdk_source/bin/cdk_source.ts, cdk_source/jest.config.js, cdk_source/lambdas/custom_resource/api_token.py
- Git tree state: captured
- Evidence fingerprint: 4299d941fb668ed0b4d086ffcf8f4ca91ac820f3fbea65fc104e2b3ba1f75948

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
