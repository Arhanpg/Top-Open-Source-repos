# awslabs/aws-simple-cicd

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-simple-cicd
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:55:32+00:00

## Project purpose

CodePipeline now natively supports Branches, PRs and Monorepos. This repository will no longer be maintained and we recommend you leverage the native functionality!

## Why this project is used

A prescriptive, serverless CI/CD platform leveraging native AWS services built using the AWS Cloud Development Kit (CDK).

## Core features

- Cloud native and built on top of AWS Serverless CI/CD tools: Cloud native and built on top of AWS Serverless CI/CD tools
  - Evidence: README.md#Features
- Runs on top of AWS Landing Zone/Control Tower: Runs on top of AWS Landing Zone/Control Tower
  - Evidence: README.md#Features
- Supports pipeline notifications via AWS SNS: Supports pipeline notifications via AWS SNS
  - Evidence: README.md#Features
- Supports branches (pipeline per branch): Supports branches (pipeline per branch)
  - Evidence: README.md#Features
- Auto-increments semantic versioning per pipeline.: Auto-increments semantic versioning per pipeline.
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, aws-cdk, aws-cdk-lib, aws-sdk, constructs, husky, source-map-support, tsort, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/cicd-s3-stack.ts, lib/cicd-stack.ts, lib/emailHandler-stack.ts, lib/iam/code-build-role.ts

## Setup and usage

- Getting started: - Administrator Guide

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-simple-cicd/blob/main/README.md
- README SHA: 711ea1c96426d5cfc9046bd25f07ddabf6b2ae4e
- Manifests: package.json
- Sampled source files: lib/cicd-s3-stack.ts, lib/cicd-stack.ts, lib/emailHandler-stack.ts, lib/iam/code-build-role.ts
- Git tree state: captured
- Evidence fingerprint: 29e1b27435295f132c26153f7f9c545a23be6f490fb9e91f12cf4b643dadff14

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
