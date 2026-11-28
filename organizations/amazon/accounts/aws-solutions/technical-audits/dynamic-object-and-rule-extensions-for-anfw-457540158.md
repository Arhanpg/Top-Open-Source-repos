# aws-solutions/dynamic-object-and-rule-extensions-for-anfw

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/dynamic-object-and-rule-extensions-for-anfw
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:22:42+00:00

## Project purpose

**You can find other AWS Solutions in the AWS Solutions Library.**

## Why this project is used

Solution to specify elastic and dynamic cloud resources as objects that can be easily referenced within AWS Network Firewall rules

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Open Policy Agent, Dockerfile, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-servicecatalogappregistry-alpha, @aws-cdk/aws-synthetics-alpha, @aws-sdk/client-auto-scaling, @aws-sdk/client-cloudformation, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-network-firewall, @aws-sdk/client-service-catalog-appregistry, @aws-sdk/client-sts, @aws-sdk/credential-providers, @aws-sdk/util-dynamodb, @types/aws-lambda, @types/jest, @types/node, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-crt, aws-lambda, aws-sdk, babel-loader, clean-webpack-plugin, constructs, eslint, eslint-config-prettier, eslint-plugin-header, eslint-plugin-prettier, jest, jest-junit, prettier, shared_types, short-uuid, source-map-support, ts-jest, ts-loader, ts-mockito, ts-node, typescript, uuid, webpack, webpack-cli, webpack-node-externals
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/lambda/canary/src/index.ts, source/lambda/firewall-auto-config/src/App.ts, source/lambda/firewall-config-api/src/App.ts, source/lambda/firewall-config-scheduler/src/App.ts

## Setup and usage

- API usage example: see more in API-Usage-example.md

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/dynamic-object-and-rule-extensions-for-anfw/blob/main/README.md
- README SHA: e2ba02b3a5648ce90ec9bbdbf1133a95c60c4f18
- Manifests: source/package.json, source/ecs_sidecar/Dockerfile, source/integration-tests/package.json, source/opa/Dockerfile, source/opa/Makefile, source/lambda/app-registry-cr/package.json
- Sampled source files: source/lambda/canary/src/index.ts, source/lambda/firewall-auto-config/src/App.ts, source/lambda/firewall-config-api/src/App.ts, source/lambda/firewall-config-scheduler/src/App.ts
- Git tree state: captured
- Evidence fingerprint: fb0fbb7d6cb0c3ec929888714b400a3e27f2b08f0f8a603bcdf12401b1e19e60

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
