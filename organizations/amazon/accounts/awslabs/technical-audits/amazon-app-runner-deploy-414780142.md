# awslabs/amazon-app-runner-deploy

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-app-runner-deploy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:44:41+00:00

## Project purpose

Registers an AWS App Runner Service and deploys the application using the source code of a given GitHub repository. Supports both source code and Docker image based service.

## Why this project is used

Registers an AWS AppRunner Service and deploys the application using the source code of a given GitHub repository. Supports both source code and Docker image based service

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @aws-sdk/client-apprunner, @aws-sdk/node-http-handler, @tsconfig/node16, @types/jest, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, esbuild, eslint, jest, ts-jest, ts-node, type-fest, typescript, yaml
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/action-configuration.test.ts, src/action-configuration.ts, src/action-helper-functions.ts

## Setup and usage

- Usage: This github action supports two types of App Runner services: source code based and docker image based.
- Usage: See action.yml for the full documentation for this action's inputs and outputs.

## Limitations and caveats

- Security Disclosures: If you would like to report a potential security issue in this project, please do not create a GitHub issue. Instead, please follow the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-app-runner-deploy/blob/main/README.md
- README SHA: f528438a266d45870cddc75dd5f7a9eca78e4bee
- Manifests: package.json
- Sampled source files: src/index.ts, src/action-configuration.test.ts, src/action-configuration.ts, src/action-helper-functions.ts
- Git tree state: captured
- Evidence fingerprint: ec21a45a284d6f39c7ede70a5c3b233d4a69865654326e51a947295063b1b64f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
