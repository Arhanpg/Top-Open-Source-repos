# aws-samples/amazon-eventbridge-freshdesk-example

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eventbridge-freshdesk-example
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:24:17+00:00

## Project purpose

This example application creates a Kinesis Data Firehose stream, a lambda function and an S3 bucket. It also sets up a custom rule on the event bus to push data to Kinesis Firehose.

## Why this project is used

This example application creates a Kinesis Data Firehose stream, a lambda function and an S3 bucket. It also sets up a custom rule on the event bus to push data to Kinesis Firehose.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambdaprocessor/index.js

## Setup and usage

- Installation Instructions: 1. Create a Freshdesk partner event source by following instructions under Adding the Amazon EventBridge app to a Freshdesk account
- Installation Instructions: 2. Create a new directory, navigate to that directory in a terminal and using command line clone the repository: git clone https://github.com/aws-samples/amazon-eventbridge-freshdesk-example.
- Installation Instructions: 3. From the command line, run:
- Installation Instructions: cd ./amazon-eventbridge-freshdesk-example
- Installation Instructions: Choose a stack name, input the partner event source name, S3 bucket name for storing event data. SAM CLI tool creates event bus, rule, Lambda function and S3 bucket.
- Installation Instructions: ==============================================
- Installation Instructions: Copyright 2020 Amazon.com, Inc. or its affiliates. All Rights Reserved.
- Installation Instructions: SPDX-License-Identifier: MIT-0

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eventbridge-freshdesk-example/blob/main/README.md
- README SHA: 4668c698d6169c321ee5af94371a241557e7e011
- Manifests: none
- Sampled source files: lambdaprocessor/index.js
- Git tree state: captured
- Evidence fingerprint: 30c9342a52e75157bf8bd84d6b408e9ede86d1c70dc035774dc029b6dc331e9c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
