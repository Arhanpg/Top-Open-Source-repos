# aws-samples/amazon-chime-sdk-call-analytics-producer

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-call-analytics-producer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T22:27:02+00:00

## Project purpose

In this demo, we will look at how to use Amazon Chime SDK call analytics without the need for a separate telephony system. Instead of using Amazon Chime SDK Voice Connector to integrate with Amazon Chime SDK call analytics, we will be streaming audio from a file to Amazon Kinesis Video Streams which will be consumed by Amazon Chime SDK call analytics. Once the audio has been sent to Amazon Chime SDK call analytics, it can be processed with the available Amazon Chime SDK call analytics processors and sinks.

## Why this project is used

In this demo, we will look at how to use Amazon Chime SDK call analytics without the need for a separate telephony system. Instead of using Amazon Chime SDK Voice Connector to integrate with Amazon Chime SDK call analytics, we will be streaming audio from a file to Amazon Kinesis Video Streams which will be consumed by Amazon Chime SDK call analytics. Once the audio has been sent to Amazon Chime SDK call analytics, it can be processed with the available Amazon Chime SDK call analytics processors and sinks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, HTML, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-chime-sdk-media-pipelines, @aws-sdk/client-dynamodb, @aws-sdk/client-kinesis-video, @aws-sdk/client-s3, @aws-sdk/client-sts, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/aws-lambda, @types/aws4, @types/fluent-ffmpeg, @types/fs-extra, @types/node, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-lambda, aws4, axios, cdk-amazon-chime-resources, constructs, css-loader, dotenv, esbuild, eslint, eslint-import-resolver-typescript, eslint-plugin-import, fastify, fluent-ffmpeg, fs-extra, html-webpack-plugin, projen, react, react-dom, style-loader, ts-loader, ts-node, typescript, webpack, webpack-cli, webpack-dev-server
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/resources/callAnalyticsProducer/src/index.ts, src/resources/kdsConsumer/index.ts, src/resources/s3Trigger/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-call-analytics-producer/blob/main/README.md
- README SHA: db0d95ff6fe1545d555ee722a108de61aa65289b
- Manifests: package.json, site/package.json, src/resources/callAnalyticsProducer/Dockerfile, src/resources/callAnalyticsProducer/src/package.json
- Sampled source files: src/index.ts, src/resources/callAnalyticsProducer/src/index.ts, src/resources/kdsConsumer/index.ts, src/resources/s3Trigger/index.ts
- Git tree state: captured
- Evidence fingerprint: 6271723d05fd574a4c758dd4a7c5ec57c600592824802ea4cf2374781d7aef2d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
