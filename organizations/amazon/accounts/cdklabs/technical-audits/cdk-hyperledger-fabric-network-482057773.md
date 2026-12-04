# cdklabs/cdk-hyperledger-fabric-network

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-hyperledger-fabric-network
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:56:25+00:00

## Project purpose

This repository contains a CDK construct to deploy a Hyperledger Fabric network running on Amazon Managed Blockchain. It builds out a member and its nodes, a VPC and associated endpoint to access them, and a set of users enrolled on the network.

## Why this project is used

CDK construct to deploy a Hyperledger Fabric network running on Amazon Managed Blockchain

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @stylistic/eslint-plugin, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdk-nag, commit-and-tag-version, constructs, eslint, eslint-config-airbnb, eslint-import-resolver-typescript, eslint-plugin-import, fabric-ca-client, fabric-common, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/client.ts, src/identity.ts, src/network.ts

## Setup and usage

- Installation: Note that this construct requires AWS CDK v2.
- Usage: A minimally complete deployment is shown below. By default, a standard network
- Usage: will be created running Hyperledger Fabric 1.4 with a single bc.t3.small node.
- Usage: import { Stack, StackProps } from 'aws-cdk-lib';
- Usage: import { Construct } from 'constructs';
- Usage: import { HyperledgerFabricNetwork } from '@cdklabs/cdk-hyperledger-fabric-network';
- Usage: class MyStack extends Stack {
- Usage: constructor(scope: Construct, id: string, props?: StackProps) {

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-hyperledger-fabric-network/blob/main/README.md
- README SHA: 159183663aa7dda86a423ee76783284ab788f5a7
- Manifests: package.json, lambdas/fabric/package.json
- Sampled source files: src/index.ts, src/client.ts, src/identity.ts, src/network.ts
- Git tree state: captured
- Evidence fingerprint: 5ccda9d15f6ccbff6d3a683ef5f5dc9d9328c6ae39d816879e72bf1cfcd15d6c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
