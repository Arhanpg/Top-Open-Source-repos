# aws-solutions/media-exchange-on-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/media-exchange-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:16:50+00:00

## Project purpose

**This solution is no longer being maintained.**

## Why this project is used

MediaExchange On AWS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Shell, JavaScript, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-servicecatalogappregistry-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, axios, axios-mock-adapter, cdk-nag, chai, constructs, jest, lodash, source-map-support, ts-jest, ts-node, typescript, uuid
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/cdk/lib/autoingest/lambda/autoingest_driver/app.py, source/cdk/lib/fixity/lambda/fixity_driver/app.py, source/cdk/lib/mediasync/lambda/mediasync_driver/app.py, source/custom-resource/lib/cfn/index.js

## Setup and usage

- Usage: You will need three AWS accounts to deploy this effectively (a) publisher, (b) subscriber and (c) MediaExchange. The CloudFormation templates are deployed in (c) MediaExchange account. It is also possible to install in a single account for testing. See the implementation guide for instructions.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/media-exchange-on-aws/blob/main/README.md
- README SHA: 751dc80880c4607749fe672b428927a2d35e041f
- Manifests: Makefile, deployment/cdk-solution-helper/package.json, source/cdk/package.json, source/custom-resource/package.json, source/cdk/lib/autoingest/Dockerfile, source/cdk/lib/autoingest/Makefile
- Sampled source files: source/cdk/lib/autoingest/lambda/autoingest_driver/app.py, source/cdk/lib/fixity/lambda/fixity_driver/app.py, source/cdk/lib/mediasync/lambda/mediasync_driver/app.py, source/custom-resource/lib/cfn/index.js
- Git tree state: captured
- Evidence fingerprint: f0badb97ac4e46e70fa34543f4f5b10a2d3a81cb30029891fe3758b1e0717c9a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
