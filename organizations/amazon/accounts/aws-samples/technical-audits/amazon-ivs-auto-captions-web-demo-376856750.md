# aws-samples/amazon-ivs-auto-captions-web-demo

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ivs-auto-captions-web-demo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:40:56+00:00

## Project purpose

> [!CAUTION] > **This code sample is a proof of concept designed exclusively for educational purposes**. It is **not** intended for production use. Its primary goal is to help you understand the concepts and capabilities of AWS services. **DO NOT** use this solution in any production environment. By using this solution, you understand and accept its risks and limitations.

## Why this project is used

An experimental solution to illustrate how Amazon Transcribe can be used in conjunction with Amazon IVS to deliver real-time captions for live streams.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, CSS, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-apigatewayv2, @aws-sdk/client-dynamodb, @aws-sdk/client-ec2, @aws-sdk/client-ecs, @aws-sdk/client-ivs, @aws-sdk/client-transcribe-streaming, archiver, js-yaml, js-yaml-cloudformation-schema, lodash, minimist, ws
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: web-ui/player-app/src/assets/icons/index.js, web-ui/player-app/src/components/App/App.js, web-ui/player-app/src/components/App/index.js, web-ui/player-app/src/components/ClosedCaptionPlayer/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

- ⛔️ This demo is experimental, and should only be used for educational purposes. Do not use this solution in any production environment. By deploying this solution, you understand and accept its risks and limitations.: ⚠️ *Deploying this demo application in your AWS account will create and consume AWS resources, which will cost money.*
- ⛔️ This demo is experimental, and should only be used for educational purposes. Do not use this solution in any production environment. By deploying this solution, you understand and accept its risks and limitations.: To get the demo running in your own AWS account, follow these instructions.
- ⛔️ This demo is experimental, and should only be used for educational purposes. Do not use this solution in any production environment. By deploying this solution, you understand and accept its risks and limitations.: 1. If you do not have an AWS account, please see How do I create and activate a new Amazon Web Services account?
- ⛔️ This demo is experimental, and should only be used for educational purposes. Do not use this solution in any production environment. By deploying this solution, you understand and accept its risks and limitations.: 2. Log into the AWS console if you are not already. Note: If you are logged in as an IAM user, ensure your account has permissions to create and manage the necessary resources and components for this application.
- ⛔️ This demo is experimental, and should only be used for educational purposes. Do not use this solution in any production environment. By deploying this solution, you understand and accept its risks and limitations.: 3. Follow the instructions for deploying to AWS.
- ⚠️ Known issues and limitations: * The solution was built for demonstration purposes only and **not for production use**.
- ⚠️ Known issues and limitations: * The solution requires streaming to an ECS container instead of directly to Amazon IVS, which may add points of failure and additional latency.
- ⚠️ Known issues and limitations: * The solution is currently **limited to a maximum connected viewers of ~200** (this limitation comes from the captions delivery mechanism, not Amazon IVS). Starting from 200 connected users and up, the execution time of the process to deliver the captions to connected clients increases and causes a timeout in the Lambda function (which is set at 3

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ivs-auto-captions-web-demo/blob/main/README.md
- README SHA: 8d55202b70dc2266cc6a04d6f9604cace9fe060f
- Manifests: configuration/package.json, deployment/package.json, serverless/stream-server/Dockerfile, serverless/transcribe-server/Dockerfile, serverless/transcribe-server/package.json, serverless/translate-server/Dockerfile
- Sampled source files: web-ui/player-app/src/assets/icons/index.js, web-ui/player-app/src/components/App/App.js, web-ui/player-app/src/components/App/index.js, web-ui/player-app/src/components/ClosedCaptionPlayer/index.js
- Git tree state: captured
- Evidence fingerprint: 4fdd694f1194a3b7e060040c870bc19d337599d03d8efa38b08cf39d594152c9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
