# amazon-archives/aws-emr-customized-scaling

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-emr-customized-scaling
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:05:00+00:00

## Project purpose

You can use the Auto Scaling feature for most EMR scaling cases. However, it does not fit for all. For example, you have a batch job to run every day in the morning, and the job need to be finished within a certain time. Thus, you need to scale out the EMR cluster and make sure it is ready before submit the job.

## Why this project is used

You can use the Auto Scaling feature for most EMR scaling cases. However, it does not fit for all. For example, you have a batch job to run every day in the morning, and the job need to be finished within a certain time. Thus, you need to scale out the EMR cluster and make sure it is ready before submit the job.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, chai, mocha
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: emr.js

## Setup and usage

- Getting Started: 1. Install Serverless Framework CLI.
- Getting Started: npm install serverless -g
- Getting Started: 1. Clone this repo and change directory the root folder
- Getting Started: 1. Create a json file named config.ENV.json, where ENV is the name of your stage. Here you can find a
- Getting Started: sample file config.dev.json.
- Getting Started: 1. Change the parameters in config.ENV.json to your custom parameters.
- Getting Started: 1. In **serverless.yml**, find cron(0 19 * * ? *). This is for CloudWatch Event to trigger the Lambda regularly.
- Getting Started: You can change it to you custom Lambda trigger time.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-emr-customized-scaling/blob/master/README.md
- README SHA: b54e5d34750fdb107a06be09eda02da084e3888b
- Manifests: package.json
- Sampled source files: emr.js
- Git tree state: captured
- Evidence fingerprint: 3822ee7e0aa21c1fa117c1bd95f849c3ce9b4baa354779fa03e77390a86ea7a8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
