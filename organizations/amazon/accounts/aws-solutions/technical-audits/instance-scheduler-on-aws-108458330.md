# aws-solutions/instance-scheduler-on-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/instance-scheduler-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T14:54:21+00:00

## Project purpose

The Instance Scheduler on AWS solution automates the starting and stopping of Amazon Elastic Compute Cloud (Amazon EC2) and Amazon Relational Database Service (Amazon RDS) instances.

## Why this project is used

A cross-account and cross-region solution that allows customers to automatically start and stop EC2 and RDS Instances

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-lambda-python-alpha, @aws-cdk/aws-neptune-alpha, @types/adm-zip, @types/jest, @types/node, @typescript-eslint/eslint-plugin, adm-zip, aws-cdk, aws-cdk-lib, aws-lambda-powertools, boto3, cdk-nag, constructs, esbuild, eslint, eslint-config-prettier, eslint-plugin-header, eslint-plugin-import, eslint-plugin-prettier, jest, jest-extended, jest-junit, jmespath, packaging, projen, pydantic, source-map-support, ts-jest, ts-node, typescript, urllib3
- Build/package tools: npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/app/instance_scheduler/main.py, deployment/cdk-solution-helper/asset-packager/index.ts, source/cli/instance_scheduler_cli/__main__.py, source/app/instance_scheduler/__init__.py

## Setup and usage

- Getting Started: To understand how to use Instance Scheduler on AWS, please review the [implementation
- Getting Started: guide](https://docs.aws.amazon.com/solutions/latest/instance-scheduler-on-aws/solution-overview.html) on the [solution
- Getting Started: landing page](https://aws.amazon.com/solutions/implementations/instance-scheduler-on-aws/). To deploy the solution, see
- Getting Started: Deploying the Solution.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-solutions/instance-scheduler-on-aws/blob/main/README.md
- README SHA: 740eaa6271671d8f6906acd487d4d3469b585c2f
- Manifests: package.json, deployment/cdk-solution-helper/package.json, source/app/pyproject.toml, source/cli/pyproject.toml
- Sampled source files: source/app/instance_scheduler/main.py, deployment/cdk-solution-helper/asset-packager/index.ts, source/cli/instance_scheduler_cli/__main__.py, source/app/instance_scheduler/__init__.py
- Git tree state: captured
- Evidence fingerprint: 3c167c5483acfbb6e7ec2c133a3e840a6081ec71846a42433861790ebd329582

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
