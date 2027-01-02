# aws-samples/amazon-honeycode-connect-integration-sample

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-honeycode-connect-integration-sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:33:28+00:00

## Project purpose

This sample implementation shows how to create and approve Amazon Connect IVR messages in Amazon Honeycode, and have them pushed live automatically. Imagine this scenario: an earthquake strikes at midnight, and you'd like your night supervisor to turn on the Earthquake emergency message in your IVR. But IT does not allow just anybody to change the contact flow, or there is a danger of accidental change if one edits the flow directly, or you don't have anybody oncall to edit the flow at midnight. All these and more are use cases where Honeycode can help you manage your Amazon Connect instance, safely, consistently, and quickly.

## Why this project is used

This repo contains the code and instructions needed to setup a Amazon Honeycode + Amazon Connect integration. You will be able to manage the IVR messages in Honeycode and push them live automatically, thus giving non technical business users the ability to manage the content of the contact flow - easily, securely, and quickly.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-dynamodb, @aws-cdk/aws-events-targets, @aws-cdk/aws-lambda, @aws-cdk/core, @aws-sdk/client-dynamodb, aws-cdk, aws-sdk, csv-stringify, jest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/ConnectPullPromptsFromDynamoDB/index.js, lambda/SavePromptsToDynamoDB/index.js, lambda/SavePromptsToS3/index.js, lib/honeycode_connect_lab-stack.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-honeycode-connect-integration-sample/blob/main/README.md
- README SHA: b63f411ce833cf927a142e828c4cec791316cfac
- Manifests: package.json, lambda/ConnectPullPromptsFromDynamoDB/package.json, lambda/SavePromptsToDynamoDB/package.json, lambda/SavePromptsToS3/package.json
- Sampled source files: lambda/ConnectPullPromptsFromDynamoDB/index.js, lambda/SavePromptsToDynamoDB/index.js, lambda/SavePromptsToS3/index.js, lib/honeycode_connect_lab-stack.js
- Git tree state: captured
- Evidence fingerprint: 350b3ac8ac93587476e6f8a29ec2d9655f6c56c02efb6f53ca1a15ee17a73205

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
