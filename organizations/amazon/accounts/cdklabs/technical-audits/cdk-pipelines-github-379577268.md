# cdklabs/cdk-pipelines-github

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-pipelines-github
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T02:28:14+00:00

## Project purpose

> The APIs in this module are experimental and under active development. > They are subject to non-backward compatible changes or removal in any future version. These are > not subject to the Semantic Versioning model and breaking changes will be > announced in the release notes. This means that while you may use them, you may need to update > your source code when upgrading to a newer version of this package.

## Why this project is used

> The APIs in this module are experimental and under active development. > They are subject to non-backward compatible changes or removal in any future version. These are > not subject to the Semantic Versioning model and breaking changes will be > announced in the release notes. This means that while you may use them, you may need to update > your source code when upgrading to a newer version of this package.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, Dockerfile, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdklabs-projen-project-types, commit-and-tag-version, constructs, decamelize, eslint, eslint-import-resolver-typescript, eslint-plugin-import, fast-json-patch, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-jest, ts-node, typescript, yaml
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/aws-credentials.ts, src/docker-credentials.ts, src/github-common.ts

## Setup and usage

- Usage: called MyStage that includes CDK stacks for your app and you want to deploy it
- Usage: to two AWS environments (BETA_ENV and PROD_ENV):
- Usage: import { ShellStep } from 'aws-cdk-lib/pipelines';
- Usage: const app = new App();
- Usage: const pipeline = new GitHubWorkflow(app, 'Pipeline', {
- Usage: synth: new ShellStep('Build', {
- Usage: awsCreds: AwsCredentials.fromOpenIdConnect({
- Usage: gitHubActionRoleArn: 'arn:aws:iam:: :role/GitHubActionRole',

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-pipelines-github/blob/main/README.md
- README SHA: 69d965c178f96497d80d01b6f5a945dbc804c1d0
- Manifests: package.json, test/demo-image/Dockerfile
- Sampled source files: src/index.ts, src/aws-credentials.ts, src/docker-credentials.ts, src/github-common.ts
- Git tree state: captured
- Evidence fingerprint: d9806efde5699e5541ba97c9f25e3433e742127953fa73f9dfdca9962fccfa7b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
