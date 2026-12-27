# awslabs/aws-sync-routes

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-sync-routes
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:06:16+00:00

## Project purpose

Synchronizes the specified route from the [main/default route table][rtb] to all [custom route tables][rtb] in the [VPC][vpc].

## Why this project is used

Synchronizes the specified route from the main/default route table to all custom route tables in the VPC.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: async-each, aws-sdk, aws-serverless-express, body-parser, express
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amplify/backend/function/awssyncroutes/src/app.js, amplify/backend/function/awssyncroutes/src/index.js, .eslintrc.js, scripts/aws-sync-routes-client.sh

## Setup and usage

- Getting Started: * Run amplify env add, which will:
- Getting Started: * Map your [AWS CLI profile][profile] to a new AWS Amplify environment
- Getting Started: * NOTE: The default AWS region specified for your AWS CLI profile will be used, such as us-east-1.
- Getting Started: Update the value (temporarily or otherwise) if you want the resources deployed elsewhere.
- Getting Started: * Deploy the root [CloudFormation stack][cfn_stack], which includes the following default resources for an AWS Amplify CLI managed project:
- Getting Started: * S3 deployment bucket
- Getting Started: * [CloudFormation root stack][cfn_stack]
- Getting Started: * [IAM AuthRole][iam_role]

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-sync-routes/blob/main/README.md
- README SHA: 10a724d5855daabe33be38c633f87c26bbbf8076
- Manifests: amplify/backend/function/awssyncroutes/src/package.json
- Sampled source files: amplify/backend/function/awssyncroutes/src/app.js, amplify/backend/function/awssyncroutes/src/index.js, .eslintrc.js, scripts/aws-sync-routes-client.sh
- Git tree state: captured
- Evidence fingerprint: fd1abd5ea938e150f4765174dae893d57eeeebb617c03edd1deea2713a6b4aa7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
