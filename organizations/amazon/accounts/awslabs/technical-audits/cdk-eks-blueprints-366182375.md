# awslabs/cdk-eks-blueprints

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cdk-eks-blueprints
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:58:03+00:00

## Project purpose

> **⚠️ Important:** EKS Blueprints is an opinionated, developer-oriented **framework** that uses AWS CDK as its provisioning engine. It is not a standard CDK construct library. It provides higher-level abstractions — builder pattern, add-on orchestration, team management, and pipeline integration — that trade fine-grained control for productivity. It is designed for development teams that want a batteries-included EKS experience without deep infrastructure expertise. If your use case requires direct control over every CDK resource, consider using the underlying aws-cdk-lib/aws-eks module directly.

## Why this project is used

AWS Quick Start Team

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, JavaScript, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/lambda-layer-kubectl-v29, @aws-cdk/lambda-layer-kubectl-v30, @aws-cdk/lambda-layer-kubectl-v31, @aws-cdk/lambda-layer-kubectl-v32, @aws-cdk/lambda-layer-kubectl-v33, @aws-cdk/lambda-layer-kubectl-v34, @aws-cdk/lambda-layer-kubectl-v35, @aws-cdk/lambda-layer-kubectl-v36, @aws-sdk/client-eks, @aws-sdk/client-secrets-manager, @eslint/js, @types/assert, @types/bcrypt, @types/dot-object, @types/jest, @types/js-yaml, @types/lodash.clonedeep, @types/node, @types/semver, @types/uuid, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, bcrypt, constructs, cpy-cli, dot-object, eslint, jest, js-yaml, json-schema-to-typescript, lodash, reflect-metadata, semver, simple-base, sync-request, ts-deepmerge, ts-jest, ts-md5, ts-node, tslog, typedoc, typescript, uuid, yaml, zod
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/addons/ack/index.ts, lib/addons/adot/index.ts, lib/addons/amp/index.ts, lib/addons/apache-airflow/index.ts

## Setup and usage

- Getting Started: The easiest way to get started with EKS Blueprints is to follow our Getting Started guide.
- What can I do with this QuickStart?: Customers can use this QuickStart to easily architect and deploy a multi-team Blueprints built on EKS. Specifically, customers can leverage the eks-blueprints module to:
- What can I do with this QuickStart?: - [x] Deploy Well-Architected EKS clusters across any number of accounts and regions.
- What can I do with this QuickStart?: - [x] Manage cluster configuration, including addons that run in each cluster, from a single Git repository.
- What can I do with this QuickStart?: - [x] Define teams, namespaces, and their associated access permissions for your clusters.
- What can I do with this QuickStart?: - [x] Create Continuous Delivery(CD) pipelines that are responsible for deploying your infrastructure.
- What can I do with this QuickStart?: - [x] Leverage GitOps-based workflows for onboarding and managing workloads for your teams.
- What can I do with this QuickStart?: You can also find a sample implementation that resides in this repository in bin/main.ts.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/cdk-eks-blueprints/blob/main/README.md
- README SHA: e3101b57c900a8f1ed5ca2c5859870488cb57eef
- Manifests: Makefile, package.json, lib/addons/ssm-agent/Dockerfile
- Sampled source files: lib/addons/ack/index.ts, lib/addons/adot/index.ts, lib/addons/amp/index.ts, lib/addons/apache-airflow/index.ts
- Git tree state: captured
- Evidence fingerprint: 753ce280af599fd7ef79c585188aa2cae22b5f1da36f0cbba64027e30ecdb24b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
