# cdklabs/cdk-codebuild-sonarcloud

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-codebuild-sonarcloud
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:39:39+00:00

## Project purpose

This CDK construct creates an AWS Codebuild action to perform static code analysis using Sonarcloud.

## Why this project is used

This CDK construct creates an AWS Codebuild action to perform static code analysis using Sonarcloud.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, .projenrc.ts

## Setup and usage

- Getting started: Here is how to include the construct in your CDK code :
- Getting started: const sonarcloudScan = new CDKCodeBuildSonarcloud(this, 'SonarcloudBuildAction', {
- Getting started: sourceOutput: sourceOutput,
- Getting started: sonarOrganizationName: 'my-sonarcloud-organization-name',
- Getting started: sonarProjectName: 'my-sonarcloud-project-name',
- Getting started: Check Here for an example on how to use the construct.

## Limitations and caveats

- Security: A Sonarcloud account is required to use this construct. Create a Sonarcloud token to connect securely to Sonarcloud from AWS CodeBuild. Store this token in your AWS account in AWS Secret Manager, name the secret "sonar-token" and use "SONAR_TOKEN" as the secret key.
- Security: Please review the AWS Secret Manager security best practices in order to securely create and manage your secret.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-codebuild-sonarcloud/blob/main/README.md
- README SHA: 5d60f40b9c76720050c6d37b55a2f1e38c7453e2
- Manifests: Dockerfile, package.json
- Sampled source files: src/index.ts, .projenrc.ts
- Git tree state: captured
- Evidence fingerprint: ba9600d1a42cf29ae84db16e0b48ae0b79f0e166bb7bbc5b5a52daf5cae0d4bd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
