# awslabs/aws-greengrass-labs-osi-pi-streaming-data-connector

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-osi-pi-streaming-data-connector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:40:09+00:00

## Project purpose

The OSI Pi Streaming Data Connector provides real-time data ingestion from OSI Pi to the AWS Industrial Data Architecture shown below. The connector is an AWS IoT Greengrass component that integrates to the Rest'ful PiWebAPI to access and ingest real-time streaming data over WebSocket’s from OSI Pi to AWS IoT Sitewise.

## Why this project is used

Provides real-time data ingestion from OSI PI Data Archive to a modern data architecture on AWS with integrations to OSI PI Asset Framework centrally managed over AWS IoT PubSub messaging.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-iotsitewise, @aws-sdk/client-secrets-manager, @aws-sdk/util-utf8-browser, aws-iot-device-sdk-v2, axios, axios-debug-log, axios-request-throttle, eslint, eslint-config-standard, eslint-plugin-import, eslint-plugin-n, eslint-plugin-promise
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.js, src/.eslintrc.js, src/configs/componentName.js, src/configs/pubsubTopics.js

## Setup and usage

- Getting Started and Usage: For detailed deployment and usage guide see the AWS OSI Pi Streaming Data Collector Developers Guide

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-osi-pi-streaming-data-connector/blob/main/README.md
- README SHA: 9a8b1ca8c9b6798f28ed3653d8ebb7e0bbb888ed
- Manifests: src/package.json
- Sampled source files: src/index.js, src/.eslintrc.js, src/configs/componentName.js, src/configs/pubsubTopics.js
- Git tree state: captured
- Evidence fingerprint: 7b832bdcc9ac03710574b72530a27b0d28f6262206393953c8bbb80e578021aa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
