# cdklabs/cdk-ethereum-node

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-ethereum-node
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:40:49+00:00

## Project purpose

This repository contains a CDK construct to deploy an Ethereum node running on Amazon Managed Blockchain. The following networks are supported:

## Why this project is used

CDK construct to deploy an Ethereum node running on Amazon Managed Blockchain

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdk-nag, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/node.ts, src/utilities.ts, .projenrc.ts

## Setup and usage

- Installation: Note that this construct requires AWS CDK v2.
- Usage: A minimally complete deployment is shown below. By default,
- Usage: a bc.t3.large node will be created on the Ethereum Mainnet.
- Usage: import { Stack, StackProps } from 'aws-cdk-lib';
- Usage: import { Construct } from 'constructs';
- Usage: import { EthereumNode, Network, InstanceType } from '@cdklabs/cdk-ethereum-node';
- Usage: export class MyStack extends Stack {
- Usage: constructor(scope: Construct, id: string, props?: StackProps) {

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-ethereum-node/blob/main/README.md
- README SHA: a1a635a10ce6a76d41495199a5190126d9c194c1
- Manifests: package.json
- Sampled source files: src/index.ts, src/node.ts, src/utilities.ts, .projenrc.ts
- Git tree state: captured
- Evidence fingerprint: 21818817d9503d06d4a093bef522643fc3ff1c718c440414faea7f442ef36051

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
