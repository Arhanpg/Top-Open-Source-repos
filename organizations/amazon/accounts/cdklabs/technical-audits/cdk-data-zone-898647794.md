# cdklabs/cdk-data-zone

- Company: Amazon
- Account: cdklabs
- Repository: https://github.com/cdklabs/cdk-data-zone
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:10:37+00:00

## Project purpose

**CDK Amazon DataZone** is an AWS CDK construct library that simplifies the creation and management of **Amazon DataZone** resources. This library enables developers to automate data governance, data cataloging, and secure data sharing across domains by using familiar infrastructure-as-code practices with AWS CDK.

## Why this project is used

**CDK Amazon DataZone** is an AWS CDK construct library that simplifies the creation and management of **Amazon DataZone** resources. This library enables developers to automate data governance, data cataloging, and secure data sharing across domains by using familiar infrastructure-as-code practices with AWS CDK.

## Core features

- Easily create and manage Amazon DataZone components, such as Domains, Projects, and Environments.: Easily create and manage Amazon DataZone components, such as Domains, Projects, and Environments.
  - Evidence: README.md#Features
- Seamless integration with the AWS CDK ecosystem, allowing users to manage DataZone resources alongside other AWS resources.: Seamless integration with the AWS CDK ecosystem, allowing users to manage DataZone resources alongside other AWS resources.
  - Evidence: README.md#Features
- Support for secure resource configurations like KMS encryption, S3 bucket management, and domain-level blueprinting.: Support for secure resource configurations like KMS encryption, S3 bucket management, and domain-level blueprinting.
  - Evidence: README.md#Features
- **Domain Creation**: Easily create Amazon DataZone Domains with encryption and other security features.: **Domain Creation**: Easily create Amazon DataZone Domains with encryption and other security features.
  - Evidence: README.md#Key Features Highlighted
- **Project Management**: Use Blueprints, Forms, and Glossaries to structure data governance.: **Project Management**: Use Blueprints, Forms, and Glossaries to structure data governance.
  - Evidence: README.md#Key Features Highlighted
- **Environment Profiles**: Manage different environments within your data projects to ensure proper data governance policies.: **Environment Profiles**: Manage different environments within your data projects to ensure proper data governance policies.
  - Evidence: README.md#Key Features Highlighted

## Technology stack

- Languages: TypeScript, Python, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/integ-runner, @aws-cdk/integ-tests-alpha, @cdklabs/cdk-cicd-wrapper-cli, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, cdk-nag, cdklabs-projen-project-types, commit-and-tag-version, constructs, eslint, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta, projen, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, assets/form/main.py, assets/glossaries/main.py, assets/glossary_terms/main.py

## Setup and usage

- Installation: To install this library, use the following npm command:
- Installation: npm install @cdklabs/cdk-data-zone
- Usage Example: Here’s an example of how to use the **@cdklabs/cdk-data-zone** library in your AWS CDK project:
- Usage Example: import { App, RemovalPolicy } from 'aws-cdk-lib';
- Usage Example: import { Key } from 'aws-cdk-lib/aws-kms';
- Usage Example: import { Bucket, BucketEncryption } from 'aws-cdk-lib/aws-s3';
- Usage Example: const app = new App();
- Usage Example: const stack = new Stack(app, 'TestStack');

## Limitations and caveats

- Security policy: Please see the SECURITY.md for more information.

## Evidence and provenance

- README: https://github.com/cdklabs/cdk-data-zone/blob/main/README.md
- README SHA: 8efd9cad500e9e06683b55d4d9e64c7a04888f98
- Manifests: package.json, .devcontainer/Dockerfile
- Sampled source files: src/index.ts, assets/form/main.py, assets/glossaries/main.py, assets/glossary_terms/main.py
- Git tree state: captured
- Evidence fingerprint: 0cde3e76d4dad5b542fa819c77ff7d26f8449bb759fd7081c99e8d353d2e295c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
