# aws-samples/amazon-chime-sdk-call-analytics-recorder

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-call-analytics-recorder
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:31:46+00:00

## Project purpose

This demo will configure and deploy an example of a call recording application using the Amazon Chime SDK Call Analytics Media Insights Pipeline feature. Additionally, this demo will produce a call summarization using the transcription of the call.

## Why this project is used

This demo will configure and deploy an example of a call recording application using the Amazon Chime SDK Call Analytics Media Insights Pipeline feature. Additionally, this demo will produce a call summarization using the transcription of the call.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Velocity Template Language, JavaScript, Shell, HTML, Dockerfile, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: 7, @aws-amplify/ui-react, @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-dynamodb, @aws-sdk/client-sagemaker, @aws-sdk/client-transcribe, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/aws-lambda, @types/jest, @types/node, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, amazon-cognito-identity-js, aws-amplify, aws-cdk, aws-cdk-lib, aws-lambda, boto3, botocore, cdk-amazon-chime-resources, certifi, charset-normalizer, cohere-sagemaker, constructs, css-loader, dotenv, dotenv-webpack, esbuild, eslint, eslint-import-resolver-typescript, eslint-plugin-import, graphql, graphql-request, graphql-tag, html-webpack-plugin, idna, jest, jest-junit, jmespath, projen, python-dateutil, react, react-dom, requests, s3transfer, six, style-loader, ts-jest, ts-loader, ts-node, typescript, urllib3, webpack, webpack-cli, webpack-dev-server
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/resources/controlSageMaker/index.ts, src/resources/notificationLambda/index.ts, src/resources/sageMakerCustomResource/index.ts

## Setup and usage

- Getting started: This demo uses a Cohere Generate Model that is available in the AWS Marketplace. In order to use this demo, you will need to subscribe to this product. This demo uses this model through a SageMaker endpoint. In order to use this model with SageMaker, you will need access to Foundation models in the SageMaker JumpStart section. Once these steps have

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-call-analytics-recorder/blob/main/README.md
- README SHA: a0d86b0fc9cd398ff34c39b89c9fac2c4ccc0691
- Manifests: package.json, src/resources/startSummarization/Dockerfile, src/resources/startSummarization/pyproject.toml, src/resources/startSummarization/requirements.txt, src/resources/server/assets/site/package.json
- Sampled source files: src/index.ts, src/resources/controlSageMaker/index.ts, src/resources/notificationLambda/index.ts, src/resources/sageMakerCustomResource/index.ts
- Git tree state: captured
- Evidence fingerprint: 037e72785e88f92a3121d2caad76b263f36d72fa751bc8a55ec19a366877889a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
