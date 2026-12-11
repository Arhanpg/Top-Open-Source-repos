# aws/aws-cdk-cli-testing

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-cdk-cli-testing
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:26:16+00:00

## Project purpose

This repository contains the integration tests of the AWS CDK CLI repository.

## Why this project is used

Tests for the AWS CDK CLI

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell, Dockerfile, Go, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudformation, @aws-sdk/client-codeartifact, @aws-sdk/client-ecr, @aws-sdk/client-ecr-public, @aws-sdk/client-ecs, @aws-sdk/client-iam, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-sns, @aws-sdk/client-sso, @aws-sdk/client-sts, @aws-sdk/credential-providers, @cdklabs/cdk-atmosphere-client, @cdklabs/eslint-plugin, @octokit/rest, @smithy/types, @smithy/util-retry, @stylistic/eslint-plugin, @types/fs-extra, @types/glob, @types/jest, @types/node, @types/semver, @types/yargs, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, axios, cdklabs-projen-project-types, chalk, commit-and-tag-version, constructs, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-jest, eslint-plugin-prettier, fs-extra, glob, jest, jest-junit, make-runnable, mockttp, node-pty, npm, p-queue, prettier, projen, semver, sinon, ts-jest, ts-mock-imports, ts-node, typescript, unique-names-generator, yaml, yargs
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/@aws-cdk-testing/cli-integ/lib/index.ts, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/app/app.js, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/app/lambda/index.js, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/sam_cdk_integ_app/src/docker/DockerImageFunctionConstruct/app.js

## Setup and usage

- Usage: --use-cli-release=2.175.0 \

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-cdk-cli-testing/blob/main/README.md
- README SHA: d43124be830786b847efc8525e7f68cd0dfc1564
- Manifests: package.json, packages/@aws-cdk-testing/cli-integ/package.json, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/app/docker/Dockerfile, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/sam_cdk_integ_app/src/docker/DockerImageFunctionConstruct/Dockerfile, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/sam_cdk_integ_app/src/docker/DockerImageFunctionConstruct/package.json, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/sam_cdk_integ_app/src/go/GoFunctionConstruct/go.mod
- Sampled source files: packages/@aws-cdk-testing/cli-integ/lib/index.ts, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/app/app.js, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/app/lambda/index.js, packages/@aws-cdk-testing/cli-integ/resources/cdk-apps/sam_cdk_integ_app/src/docker/DockerImageFunctionConstruct/app.js
- Git tree state: captured
- Evidence fingerprint: ceea94accdba52e4e195bcfee15e07ea2e952c89d76c6f27c3e93dee746e65c3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
