# aws-samples/amazon-eventbridge-cdk-audit-service-sample

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eventbridge-cdk-audit-service-sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:21:54+00:00

## Project purpose

This repository contains a sample audit service where its components are decoupled through the use of Amazon EventBridge. When an audit event happens, it is put into a custom bus where different rules evaluate if their corresponding targets should be notified of the event based on the patterns their are interested to.

## Why this project is used

Sample of a decoupled audit service using Amazon EventBridge and AWS Step Functions. Provisioned with AWS CDK.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-dynamodb, @aws-sdk/client-eventbridge, @aws-sdk/client-s3, @types/aws-lambda, @types/chai, @types/jest, @types/mocha, @types/node, @types/sinon, @types/sinon-chai, aws-cdk, aws-cdk-lib, chai, constructs, jest, mocha, sinon, sinon-chai, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/lambda/save-to-s3/index.ts, lib/audit-service-sample-stack.spec.ts, lib/audit-service-sample-stack.ts, lib/audit-service-sample-stage.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eventbridge-cdk-audit-service-sample/blob/main/README.md
- README SHA: a05d1819adebc145a34f18c053fe86849b269383
- Manifests: package.json, test/package.json, lib/lambda/save-to-s3/package.json
- Sampled source files: lib/lambda/save-to-s3/index.ts, lib/audit-service-sample-stack.spec.ts, lib/audit-service-sample-stack.ts, lib/audit-service-sample-stage.ts
- Git tree state: captured
- Evidence fingerprint: f18ab575683cc460385f94bef6cc8b7870a1e853448bdf3a9995f62a5f9753bf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
