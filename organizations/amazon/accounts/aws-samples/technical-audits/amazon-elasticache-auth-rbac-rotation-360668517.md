# aws-samples/amazon-elasticache-auth-rbac-rotation

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-elasticache-auth-rbac-rotation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:00:17+00:00

## Project purpose

The example will create an secret in AWS SecretsManager that will be used as the auth token in the ElastiCache Redis replication group. The secret will have a rotation policy defined and a custom Lambda function that will be called whenever the secret needs to be rotated.

## Why this project is used

A sample implementation of AWS Secrets Manager custom rotation against an ElastiCache replication group with Auth token authentication.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/aws-elasticache, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-secretsmanager, @aws-cdk/aws-sns, @aws-cdk/aws-sns-subscriptions, @aws-cdk/aws-sqs, @aws-cdk/core, @types/jest, @types/node, aws-cdk, jest, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.ts, lib/lambda/lambda_rotator/lambda_handler.py, lib/lambda/lambda_tester/lambda_tester.py, lib/redisRbacUser.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-elasticache-auth-rbac-rotation/blob/main/README.md
- README SHA: 7b0b58bb4f2f7d7c11ad75fd96311b36b806af16
- Manifests: package.json
- Sampled source files: index.ts, lib/lambda/lambda_rotator/lambda_handler.py, lib/lambda/lambda_tester/lambda_tester.py, lib/redisRbacUser.ts
- Git tree state: captured
- Evidence fingerprint: b1d80e5e5d042694b981c0574d61691a229ac31e099ba8e5f2395c8e913b3952

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
