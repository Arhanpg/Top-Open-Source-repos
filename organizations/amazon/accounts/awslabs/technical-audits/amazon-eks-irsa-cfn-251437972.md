# awslabs/amazon-eks-irsa-cfn

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-eks-irsa-cfn
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:12:25+00:00

## Project purpose

> [!IMPORTANT] > This repository has been archived and will no longer receive updates. The functionality it > provides is no longer necessary -- please consider using > EKS Pod Identities > instead of IAM Roles for Service Accounts to allow your Pods to obtain AWS IAM credentials. > Alternatively, you can use CDK's native > ServiceAccount functionality. > **Use this repository at your own risk as it is no longer being monitored for dependency > vulnerabilities or other security issues.**

## Why this project is used

AWS CloudFormation and CDK Construct Library for IAM Roles for EKS Service Accounts

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-cloudformation, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/core, @types/jest, @types/node, aws-cdk, aws-sdk, aws-sdk-mock, eslint, jest, lambda-tester, nock, standard, ts-jest, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.ts, lambda-packages/identity_provider_handler/index.js, lambda-packages/role_handler/index.js, lib/cfn.ts

## Setup and usage

- CDK Construct Library usage: Install the Construct Library into your TypeScript project as follows:
- CDK Construct Library usage: npm install amazon-eks-irsa-cfn
- CDK Construct Library usage: In your source code, import the Construct classes:
- CDK Construct Library usage: import { Role, OIDCIdentityProvider } from "amazon-eks-irsa-cfn";
- CDK Construct Library usage: Then declare the Constructs in your CDK Stack or Construct. The Role class
- CDK Construct Library usage: implements IRole and can be used anywhere an IRole is needed.
- CDK Construct Library usage: https://docs.aws.amazon.com/cdk/api/latest/docs/@aws-cdk_aws-iam.Role.html for a
- CDK Construct Library usage: list of additional properties that can be supplied when instantiating a Role.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-eks-irsa-cfn/blob/main/README.md
- README SHA: 19291f7f3dc9e4ec8d18d765595dc0fc2d1b31ee
- Manifests: package.json, lambda-packages/identity_provider_handler/package.json, lambda-packages/role_handler/package.json
- Sampled source files: lib/index.ts, lambda-packages/identity_provider_handler/index.js, lambda-packages/role_handler/index.js, lib/cfn.ts
- Git tree state: captured
- Evidence fingerprint: 0ca24c0cbae2ea766b62592fcce99c2c78d183e39d62a6a8406adca67eafa118

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
