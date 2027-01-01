# aws-samples/amazon-fraud-detector-with-cognito

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-fraud-detector-with-cognito
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:21:07+00:00

## Project purpose

This application demostrates how to implement Amazon Fraud Detector along with Amazon Cognito User Pools with customized auth flows and utilizing Cognito Lambda triggers to implement friction in the registration process for users whose fraud risk score is medium.

## Why this project is used

A CDK Application containing Stacks that deploy necessary resources required to implement a real-time fraud detection and prevention system using Amazon Fraud Detector and Amazon Cognito.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-apigateway, @aws-cdk/aws-cognito, @aws-cdk/aws-dynamodb, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-event-sources, @aws-cdk/aws-pinpoint, @aws-cdk/core, aws-cdk, dotenv, jest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/afd-friction-cdk-stack-api.js, lib/afd-friction-cdk-stack-pinpoint.js, lib/afd-friction-cdk-stack.js, lib/gen-api-key.js

## Setup and usage

- Installation: 1. Clone this repository and change directory
- Installation: git clone afd-cognito-demo
- Installation: 2. Install the required CDK Modules
- Installation: 3. Update the .env file with the necessary information. You will need to provide the AWS account number and region you wish to deploy this application to. You will also need information about Amazon Fraud Detector' detector name, version, event type name and entity type names that you created as part of the pre-requisites. For example
- Installation: AWS_ACCOUNT_NUMBER=111122223333
- Installation: AFD_DETECTOR_NAME=sample_detector
- Installation: AFD_DETECTOR_VERSION=1
- Installation: AFD_EVENT_TYPE=sample_registration

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-fraud-detector-with-cognito/blob/main/README.md
- README SHA: a822a7fd06581fa6f9689b03bdb3031341b64237
- Manifests: package.json
- Sampled source files: lib/afd-friction-cdk-stack-api.js, lib/afd-friction-cdk-stack-pinpoint.js, lib/afd-friction-cdk-stack.js, lib/gen-api-key.js
- Git tree state: captured
- Evidence fingerprint: 6545419dcc031c3bc2ca529592b82f508a44b700f85ba904a413e4938cf5d317

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
