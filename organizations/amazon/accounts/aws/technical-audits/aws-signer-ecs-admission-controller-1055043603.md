# aws/aws-signer-ecs-admission-controller

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-signer-ecs-admission-controller
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:25:09+00:00

## Project purpose

The AWS Signer Admission Controller for Amazon Elastic Container Service (ECS) is an AWS Lambda-based solution that performs deployment-time verification of container image signatures for ECS workloads. When configured as an ECS lifecycle hook, the admission controller will inspect the signatures of any images deployed to the associated ECS cluster. Depending on how it is configured, it can either prevent untrusted code from being deployed, or it can provide alerts when that happens.

## Why this project is used

Admission controller for validating container image signatures during ECS deployments using AWS Signer

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-ecr, @aws-sdk/client-ecs, @tsconfig/node22, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, eslint, eslint-config-prettier, prettier, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ecr-helper.ts, src/flags.ts, src/main.ts, src/notation-helper.ts

## Setup and usage

- Getting Started: To use the AWS Signer admission controller for ECS, please refer to this blog post: https://aws.amazon.com/blogs/containers/streamline-container-image-signatures-with-amazon-ecr-managed-signing/

## Limitations and caveats

- Security Disclosures: To report a potential security issue, please do not create a new Issue in the repository. Instead, please report using the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/aws/aws-signer-ecs-admission-controller/blob/main/README.md
- README SHA: 12b9bd5f77ac0f4b6377bc742b689940aa31e5a1
- Manifests: package.json
- Sampled source files: src/ecr-helper.ts, src/flags.ts, src/main.ts, src/notation-helper.ts
- Git tree state: captured
- Evidence fingerprint: d5aea7d71cb5c3e44dd35551ddb2b6c1756bb1b66dbfa47ad262111c9e6dc00d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
