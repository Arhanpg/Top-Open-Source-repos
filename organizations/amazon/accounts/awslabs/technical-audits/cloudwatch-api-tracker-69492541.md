# awslabs/cloudwatch-api-tracker

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cloudwatch-api-tracker
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:07:11+00:00

## Project purpose

This application was designed to give customers greater insight into their AWS API usage by generating custom CloudWatch Metrics based on CloudTrail logs.

## Why this project is used

This application (in the form of a lambda function) will publish CloudWatch metrics based on API usage. It listens to a CloudWatch Log Stream that is associated with a CloudTrail log and publishes metrics in specified batches.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nodejs/app.js

## Setup and usage

- AWS API Usage Tracker: This application was designed to give customers greater insight into their AWS API usage by generating custom CloudWatch Metrics based on CloudTrail logs.
- AWS API Usage Tracker: **AUTHORS:** Joe Hsieh, Uzi Ashkenazi, Ho Ming Li, Jeremy Wallace
- Installation: Below are two different ways of configuring your AWS environment to collect metrics on API usage using this lambda function. You could configure the AWS environment with the command line, or through the web console.
- Quick Start - Command Line Installation (Recommended): 1. If you do not have an s3 bucket you can use, create one.
- Quick Start - Command Line Installation (Recommended): 2. Define the S3 bucket and prefix for SAM artifacts
- Quick Start - Command Line Installation (Recommended): $ export S3_PREFIX=cloudwatch-api-tracker-sam-artifacts
- Quick Start - Command Line Installation (Recommended): 3. Transform the SAM template to get the output template for CloudFormation
- Quick Start - Command Line Installation (Recommended): $ aws cloudformation package --template-file sam.yaml --output-template-file sam-output.yaml --s3-bucket $S3_BUCKET --s3-prefix $S3_PREFIX

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/cloudwatch-api-tracker/blob/master/README.md
- README SHA: c9f37e39cdd4e8cc1f11d02c6765de4416a09811
- Manifests: nodejs/package.json
- Sampled source files: nodejs/app.js
- Git tree state: captured
- Evidence fingerprint: d69df24db12913d56a0910892dd26aad3c73ce0f5b725916300f4304090d5f34

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
