# cdklabs/cdk-cicd-wrapper

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-cicd-wrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:02:32+00:00

## Project purpose

> [!NOTE] > npm install gives you the Autopilot line this README describes. The 0.x (Blueprint) line has a different > API: see the Blueprint (0.x) documentation, and the > Migration Guide to move from it. samples/cdk-cicd-wrapper-example/ is a complete Autopilot > example.

## Why this project is used

This repository contains the infrastructure as code to wrap your AWS CDK project with CI/CD around it.

## Core features

- CodeBuild in a VPC, in a private VPC with a NAT gateway, or behind an HTTP proxy.: CodeBuild in a VPC, in a private VPC with a NAT gateway, or behind an HTTP proxy.
  - Evidence: README.md#Features
- Dependency and code security scanning (npm audit, pip-audit, Bandit, Semgrep, ShellCheck) and open-source: Dependency and code security scanning (npm audit, pip-audit, Bandit, Semgrep, ShellCheck) and open-source
  - Evidence: README.md#Features
- A private npm registry or CodeArtifact for your own packages.: A private npm registry or CodeArtifact for your own packages.
  - Evidence: README.md#Features
- Default-on security hardening (cdk-nag and hardening aspects) applied to every stack.: Default-on security hardening (cdk-nag and hardening aspects) applied to every stack.
  - Evidence: README.md#Features
- TypeScript and JavaScript CDK apps run the pipeline through cdk-cicd exec; Python, Java and .NET apps can apply the: TypeScript and JavaScript CDK apps run the pipeline through cdk-cicd exec; Python, Java and .NET apps can apply the
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, Shell, JavaScript, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/app-staging-synthesizer-alpha, @aws-cdk/cloud-assembly-schema, @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @aws-sdk/client-s3, @aws-sdk/credential-providers, @cdklabs/cdk-cicd-wrapper, @cdklabs/cdk-cicd-wrapper-cli, @cloudcomponents/cdk-pull-request-approval-rule, @cloudcomponents/cdk-pull-request-check, @commitlint/cli, @commitlint/config-conventional, @types/fs-extra, @types/jest, @types/node, @types/semver, @types/yargs, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @typescript-eslint/typescript-estree, aislop, all-contributors-cli, aws-cdk, aws-cdk-lib, cdk-nag, cdk-pipelines-github, cdklabs-projen-project-types, commit-and-tag-version, constructs, csv, eslint, eslint-config-prettier, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, fs-extra, globby, husky, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, node-fetch, prettier, projen, semver, shx, ts-jest, ts-node, tslog, typescript, yaml, yargs
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/@cdklabs/cdk-cicd-wrapper-cli/src/index.ts, packages/@cdklabs/cdk-cicd-wrapper-cli/src/mcp/server.ts, packages/@cdklabs/cdk-cicd-wrapper/src/appconfig/index.ts, packages/@cdklabs/cdk-cicd-wrapper/src/index.ts

## Setup and usage

- Quick start: From a CDK app (for example a fresh cdk init app --language typescript):
- Quick start: npm i @cdklabs/cdk-cicd-wrapper @cdklabs/cdk-cicd-wrapper-cli
- Quick start: npx cdk-cicd init --stages dev,prod # writes cicd.config.ts; sets cdk.json's app and bootstrap qualifier
- Quick start: init warns when your stack's env line is still commented out. In bin/, uncomment it, so every stack names
- Quick start: its account (cdk-cicd exec sets both variables for each stage), and give the stack a name per stage:
- Quick start: import { stageStackName } from '@cdklabs/cdk-cicd-wrapper';
- Quick start: new MyProjectStack(app, 'MyProjectStack', {
- Quick start: env: { account: process.env.CDK_DEFAULT_ACCOUNT, region: process.env.CDK_DEFAULT_REGION },

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-cicd-wrapper/blob/main/README.md
- README SHA: 1832a2838038f10e745f162a87ee71b3d332e103
- Manifests: package.json, samples/cdk-cicd-wrapper-example/package.json, samples/cdk-python-example/requirements.txt, samples/security-plugins-proof/package.json, packages/@cdklabs/cdk-cicd-wrapper-cli/package.json, packages/@cdklabs/cdk-cicd-wrapper/package.json
- Sampled source files: packages/@cdklabs/cdk-cicd-wrapper-cli/src/index.ts, packages/@cdklabs/cdk-cicd-wrapper-cli/src/mcp/server.ts, packages/@cdklabs/cdk-cicd-wrapper/src/appconfig/index.ts, packages/@cdklabs/cdk-cicd-wrapper/src/index.ts
- Git tree state: captured
- Evidence fingerprint: 0472f35471900db9db6fea3a677e2c4a51fd20e7b21691697348d6b2dd6ff5cf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
