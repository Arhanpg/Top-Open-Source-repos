# awslabs/amazon-mission-solutions-auth-server

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-mission-solutions-auth-server
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:09:03+00:00

## Project purpose

A complete authentication server for Amazon Mission Solutions (AMS) using Keycloak, deployed with AWS CDK.

## Why this project is used

A complete authentication server for Amazon Mission Solutions (AMS) using Keycloak, deployed with AWS CDK.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, JavaScript, Dockerfile, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-secrets-manager, @aws-sdk/client-ssm, @eslint/js, @types/babel__core, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, axios, cdk-nag, constructs, eslint, eslint-config-prettier, eslint-plugin-import, eslint-plugin-jest, eslint-plugin-prettier, eslint-plugin-simple-import-sort, fast-check, globals, jest, jose, prettier, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk/bin/app.ts, cdk/index.ts, cdk/lambda/keycloak-config/index.ts, cdk/lambda/keycloak-config/src/aws-utils.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: - All credentials are stored in AWS Secrets Manager
- Security: - Keycloak admin password is randomly generated during deployment
- Security: - Database is encrypted at rest and in transit
- Security: - TLS is required for public-facing deployments (HTTP-only allowed for internal deployments)
- Security: - Automatic ACM certificate creation with DNS validation when hosted zone is provided
- Security: - ACM handles automatic certificate renewal (no manual intervention needed)
- Security: - Private subnets are used for all resources except the load balancer
- Security: - Least-privilege IAM policies for all resources

## Evidence and provenance

- README: https://github.com/awslabs/amazon-mission-solutions-auth-server/blob/main/README.md
- README SHA: 37d5d9040f0bf9510a6f46df71aba10d59314352
- Manifests: cdk/package.json, docker/Dockerfile, cdk/lambda/keycloak-config/package.json
- Sampled source files: cdk/bin/app.ts, cdk/index.ts, cdk/lambda/keycloak-config/index.ts, cdk/lambda/keycloak-config/src/aws-utils.ts
- Git tree state: captured
- Evidence fingerprint: 67255f11058566dadcc0f019e16a17b694338ff8a30f8e54b9b7ad80bb5547cb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
