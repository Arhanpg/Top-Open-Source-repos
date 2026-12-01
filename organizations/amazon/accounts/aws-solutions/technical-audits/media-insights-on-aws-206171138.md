# aws-solutions/media-insights-on-aws

- Company: Amazon
- Account: aws-solutions
- Repository: https://github.com/aws-solutions/media-insights-on-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T08:49:42+00:00

## Project purpose

Media Insights on AWS is a development framework for building serverless applications that process video, images, audio, and text on AWS. It takes care of workflow orchestration and data persistence so that you can focus on workflow development. By addressing the concerns of running workflows, Media Insights on AWS empowers you to build applications faster with the benefit of inheriting a pre-built and robust back end.

## Why this project is used

A serverless framework to accelerate the development of applications that discover next-generation insights in your video, audio, text, and image resources by utilizing AWS Machine Learning and Media services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-xray-sdk, cdk-nag, constructs, jest, jest-cdk-snapshot, jsonpickle, pymediainfo, requests, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: deployment/cdk-solution-helper/index.js, source/dataplaneapi/app.py, source/workflow/app.py, source/anonymized-data-logger/lib/cfnresponse.py

## Setup and usage

- Installation Parameters: You can deploy Media Insights on AWS in your AWS account with the one-click deploy buttons shown above.

## Limitations and caveats

- Limitations: The Cloud Formation stack name for Media Insights on AWS must be 12 or fewer characters long. This will ensure all the resources in the stack remain under the maximum length allowed by Cloud Formation.
- Limitations: Media Insights on AWS does not inherently limit media attributes such as file size or video duration. Those limitations depend on the services used in user-defined workflows. For example, if a workflow uses Amazon Rekognition, then that workflow will be subject to the limitations listed in the guidelines and quotas for Amazon Rekognition. For those
- Security: Media Insights on AWS uses AWS_IAM to authorize REST API requests. The following screenshot shows how to test authentication to the Media Insights on AWS API using Postman. Be sure to specify the AccessKey and SecretKey for your own AWS environment.
- Security: For more information, see the Implementation Guide.
- Known Issues: Visit the Issue page in this repository for known issues and feature requests.

## Evidence and provenance

- README: https://github.com/aws-solutions/media-insights-on-aws/blob/main/README.md
- README SHA: 84ac806b299023059e4cdc688cdd83a4aaa8f1cb
- Manifests: docs/Makefile, deployment/cdk-solution-helper/package.json, deployment/lambda_layer_factory/Dockerfile, deployment/lambda_layer_factory/requirements.txt, source/anonymized-data-logger/requirements.txt, source/cdk/package.json
- Sampled source files: deployment/cdk-solution-helper/index.js, source/dataplaneapi/app.py, source/workflow/app.py, source/anonymized-data-logger/lib/cfnresponse.py
- Git tree state: captured
- Evidence fingerprint: cc85c5a001d12e6c1d3a681b74401be4a916331735614109b0bc6e68ec430ae2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
