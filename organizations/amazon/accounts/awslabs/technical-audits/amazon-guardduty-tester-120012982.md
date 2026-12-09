# awslabs/amazon-guardduty-tester

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-guardduty-tester
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:50:12+00:00

## Project purpose

This repository contains scripts and guidance that can be used as a proof-of-concept to generate Amazon GuardDuty findings related to real AWS resources. There are multiple tests that can be run independently or together depending on the findings you are looking to generate. These scripts do not generate examples for every possible GuardDuty finding type but do help provide insight that can help in understanding how to view and respond to GuardDuty findings for resources deployed in your environment.

## Why this project is used

This repository can be used to generate and evaluate findings detected by Amazon GuardDuty

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, TypeScript, JavaScript, PHP, Java, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/lambda-layer-kubectl-v32, @types/jest, @types/node, @typescript-eslint/eslint-plugin, aws-cdk, aws-cdk-lib, aws_lambda_powertools, constructs, eslint, eslint-config-prettier, eslint-config-standard-with-typescript, eslint-plugin-import, eslint-plugin-n, eslint-plugin-prettier, eslint-plugin-promise, eslint-plugin-simple-import-sort, jest, prettier, source-map-support, ts-jest, ts-node, typescript, urllib3
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/common/access/iam/cfn-action-lambda-role.ts, lib/common/access/iam/debian-role.ts, lib/common/access/iam/driver-role.ts, lib/common/access/iam/ecs-task-execution-role.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-guardduty-tester/blob/master/README.md
- README SHA: 57fcb1534664c0f246e47157424968b5e2f3c82e
- Manifests: package.json, lib/common/testResources/Dockerfile, lib/common/compute/lambda/cfn_on_event/requirements.txt, lib/common/compute/lambda/setting_restore/requirements.txt, lib/common/compute/lambda/tester_lambda/requirements.txt
- Sampled source files: lib/common/access/iam/cfn-action-lambda-role.ts, lib/common/access/iam/debian-role.ts, lib/common/access/iam/driver-role.ts, lib/common/access/iam/ecs-task-execution-role.ts
- Git tree state: captured
- Evidence fingerprint: 8794919d211d79c4b435415d888e3b5bc682e861580e113dd53f77578896e888

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
