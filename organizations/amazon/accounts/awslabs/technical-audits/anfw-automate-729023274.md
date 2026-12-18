# awslabs/anfw-automate

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/anfw-automate
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:33:12+00:00

## Project purpose

An event-based serverless application that automatically performs CRUD operations on AWS Network Firewall rule-groups and rules based on distributed configuration files. The application consist of three modules:

## Why this project is used

Automate rule management for AWS Network Firewall

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, Makefile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-lambda-python-alpha, @types/jest, @types/node, ajv, ajv-formats, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/bin/app.ts, app/jest.config.js, app/lib/app_pipeline_stack.ts, app/lib/app_stages.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/anfw-automate/blob/main/README.md
- README SHA: 2d7cd501dc96145424a101c79afc88e2e8fac210
- Manifests: Makefile, app/Makefile, app/package.json, firewall/Makefile, firewall/package.json, shared/package.json
- Sampled source files: app/bin/app.ts, app/jest.config.js, app/lib/app_pipeline_stack.ts, app/lib/app_stages.ts
- Git tree state: captured
- Evidence fingerprint: 9acf321374b703857dbcb2ffbf938a7ef3cb7a68e1fbd1fd4479b7d6dffed2be

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
