# aws-samples/amazon-connect-custom-ccp

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-custom-ccp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:21:00+00:00

## Project purpose

amazon-connect-custom-ccp provides a way to build a custom ccp dashboard for your Amazon Connect contact center. These instructions focus on how to use the software to create a ccp dashboard. This dashboard will display:

## Why this project is used

Sample code for building a serverless CCP dashboard for Amazon Connect.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-apigateway, @aws-cdk/aws-cloudfront, @aws-cdk/aws-dynamodb, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-lambda-event-sources, @aws-cdk/aws-logs, @aws-cdk/aws-logs-destinations, @aws-cdk/aws-s3, @aws-cdk/aws-sqs, @aws-cdk/aws-ssm, @aws-cdk/core, @awsui/components-react, @awsui/global-styles, amazon-connect-streams, aws-amplify, aws-amplify-react, aws-cdk, aws-northstar, aws-sdk, react, react-dom, react-phone-input-2, react-router-dom, react-scripts
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ccp-cdk-infra/lib/lambdaCode/getActiveAgents/index.js, ccp-cdk-infra/lib/lambdaCode/getAvrAbandTime/index.js, ccp-cdk-infra/lib/lambdaCode/getAvrQueueTime/index.js, ccp-cdk-infra/lib/lambdaCode/getCallIntents/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-custom-ccp/blob/main/README.md
- README SHA: f769b1e4603a2086cdf188d3d0bfc944e4a0d3a6
- Manifests: ccp-cdk-infra/package.json, ccp-ui/package.json
- Sampled source files: ccp-cdk-infra/lib/lambdaCode/getActiveAgents/index.js, ccp-cdk-infra/lib/lambdaCode/getAvrAbandTime/index.js, ccp-cdk-infra/lib/lambdaCode/getAvrQueueTime/index.js, ccp-cdk-infra/lib/lambdaCode/getCallIntents/index.js
- Git tree state: captured
- Evidence fingerprint: 849e21c9f46fcb8e918fd49c5a30106a22631766575f87eb75fe131a526c4d3d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
