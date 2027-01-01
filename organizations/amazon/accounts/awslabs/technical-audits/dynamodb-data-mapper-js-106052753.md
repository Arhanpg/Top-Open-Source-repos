# awslabs/dynamodb-data-mapper-js

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/dynamodb-data-mapper-js
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:34:33+00:00

## Project purpose

This repository hosts several packages that collectively make up an object to document mapper for JavaScript applications using Amazon DynamoDB.

## Why this project is used

A schema-based data mapper for Amazon DynamoDB.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws/dynamodb-auto-marshaller, @aws/dynamodb-batch-iterator, @aws/dynamodb-data-mapper, @aws/dynamodb-data-marshaller, @aws/dynamodb-expressions, @aws/dynamodb-query-iterator, @types/jest, @types/node, @types/uuid, aws-sdk, jest, lerna, reflect-metadata, tslib, typedoc, typescript, utf8-bytes, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/dynamodb-auto-marshaller/src/index.ts, packages/dynamodb-batch-iterator/src/index.ts, packages/dynamodb-data-mapper-annotations/src/index.ts, packages/dynamodb-data-mapper/src/index.ts

## Setup and usage

- Getting started: The @aws/dynamodb-data-mapper package provides
- Getting started: a simple way to persist and load an application's domain objects to and from
- Getting started: Amazon DynamoDB. When used together with the decorators provided by [the
- Getting started: @aws/dynamodb-data-mapper-annotations package](packages/dynamodb-data-mapper-annotations),
- Getting started: you can describe the relationship between a class and its representation in
- Getting started: DynamoDB by adding a few decorators:
- Getting started: } from '@aws/dynamodb-data-mapper-annotations';
- Getting started: class MyDomainObject {

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/dynamodb-data-mapper-js/blob/master/README.md
- README SHA: 7776af8ffb333069dd5e64adbb2396e5bf0c03ff
- Manifests: package.json, packages/dynamodb-auto-marshaller/package.json, packages/dynamodb-batch-iterator/package.json, packages/dynamodb-data-mapper-annotations/package.json, packages/dynamodb-data-mapper/package.json, packages/dynamodb-data-marshaller/package.json
- Sampled source files: packages/dynamodb-auto-marshaller/src/index.ts, packages/dynamodb-batch-iterator/src/index.ts, packages/dynamodb-data-mapper-annotations/src/index.ts, packages/dynamodb-data-mapper/src/index.ts
- Git tree state: captured
- Evidence fingerprint: 5b4d0a7e607725e6e53fd0b5e69ff641e6c15786c21fccb53a84f558de09d5de

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
