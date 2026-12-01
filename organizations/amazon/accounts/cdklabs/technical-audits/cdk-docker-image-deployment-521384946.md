# cdklabs/cdk-docker-image-deployment

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-docker-image-deployment
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:18:55+00:00

## Project purpose

This module allows you to copy docker image assets to a repository you control. This can be necessary if you want to build a Docker image in one CDK app and consume it in a different app or outside the CDK, or if you want to apply a lifecycle policy to all images of a part of your application.

## Why this project is used

This module allows you to copy docker image assets to a repository you control. This can be necessary if you want to build a Docker image in one CDK app and consume it in a different app or outside the CDK, or if you want to apply a lifecycle policy to all images of a part of your application.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @stylistic/eslint-plugin, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, aws-sdk, commit-and-tag-version, constructs, esbuild, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/codebuild-handler/index.ts, src/index.ts, src/destination.ts, src/docker-image-deployment.ts

## Setup and usage

- Getting Started: Below is a basic example for how to use the DockerImageDeployment API:
- Getting Started: import * as ecr from 'aws-cdk-lib/aws-ecr';
- Getting Started: import * as imagedeploy from 'cdk-docker-image-deployment';
- Getting Started: const repo = ecr.Repository.fromRepositoryName(this, 'MyRepository', 'myrepository');
- Getting Started: new imagedeploy.DockerImageDeployment(this, 'ExampleImageDeploymentWithTag', {
- Getting Started: source: imagedeploy.Source.directory('path/to/directory'),
- Getting Started: destination: imagedeploy.Destination.ecr(repo, {

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-docker-image-deployment/blob/main/README.md
- README SHA: 5bbba336311c537f8d5dd54410549260d0416af8
- Manifests: package.json, test/assets/test1/Dockerfile, test/assets/test2/Dockerfile
- Sampled source files: src/codebuild-handler/index.ts, src/index.ts, src/destination.ts, src/docker-image-deployment.ts
- Git tree state: captured
- Evidence fingerprint: ecdcbb9412243d00ef45a0cb3da67006ddf2e2c681b49d0df2a0726d61dc0066

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
