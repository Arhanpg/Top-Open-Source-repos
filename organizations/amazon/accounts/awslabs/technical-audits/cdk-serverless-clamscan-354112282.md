# awslabs/cdk-serverless-clamscan

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cdk-serverless-clamscan
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:59:31+00:00

## Project purpose

An aws-cdk construct that uses ClamAV® to scan newly uploaded objects to Amazon S3 for viruses. The construct provides a flexible interface for a system to act based on the results of a ClamAV virus scan. Check out this blogpost for a guided walkthrough.

## Why this project is used

An aws-cdk construct that uses ClamAV® to scan newly uploaded objects to Amazon S3 for viruses. The construct provides a flexible interface for a system to act based on the results of a ClamAV virus scan. Check out this blogpost for a guided walkthrough.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdk-nag, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-jest, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, .projenrc.js, assets/lambda/code/download_defs/lambda.py, assets/lambda/code/initialize_defs_cr/lambda.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/cdk-serverless-clamscan/blob/main/README.md
- README SHA: b99202c9660f460613a27887158ce9f3399108e6
- Manifests: package.json, pyproject.toml, assets/lambda/code/download_defs/Dockerfile, assets/lambda/code/scan/Dockerfile
- Sampled source files: src/index.ts, .projenrc.js, assets/lambda/code/download_defs/lambda.py, assets/lambda/code/initialize_defs_cr/lambda.py
- Git tree state: captured
- Evidence fingerprint: 61eb7380dddb2e8342f07ce8c38a971197ea6c1d90ddb33ab16acb2fd391b661

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
