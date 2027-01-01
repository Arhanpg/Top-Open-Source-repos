# awslabs/device-monitor

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/device-monitor
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:02:08+00:00

## Project purpose

Licensed to the Apache Software Foundation (ASF) under one or more contributor license agreements. See the NOTICE file distributed with this work for additional information regarding copyright ownership. The ASF licenses this file to you under the Apache License, Version 2.0 (the "License"); you may not use this file except in compliance with the License. You may obtain a copy of the License at

## Why this project is used

Device monitor for AWS IoT core devices (alternative to IoT FleetHub)

## Core features

- **Device Monitoring**: Track connection status, metrics, and health of all devices: **Device Monitoring**: Track connection status, metrics, and health of all devices
  - Evidence: README.md#Features
- **Device Shadow Management**: Manage device state through AWS IoT Device Shadows: **Device Shadow Management**: Manage device state through AWS IoT Device Shadows
  - Evidence: README.md#Features
- **Advanced Filtering**: Search and filter devices based on multiple criteria, including date-time ranges: **Advanced Filtering**: Search and filter devices based on multiple criteria, including date-time ranges
  - Evidence: README.md#Features
- **User Preferences**: Store and retrieve user view preferences, including favorite devices and filters: **User Preferences**: Store and retrieve user view preferences, including favorite devices and filters
  - Evidence: README.md#Features
- **Customizable Dashboards**: Create and configure personalized dashboards for monitoring: **Customizable Dashboards**: Create and configure personalized dashboards for monitoring
  - Evidence: README.md#Features
- **Device Scheduling**: Configure and manage device schedules: **Device Scheduling**: Configure and manage device schedules
  - Evidence: README.md#Features
- **Firmware Management**: Track device firmware jobs: **Firmware Management**: Track device firmware jobs
  - Evidence: README.md#Features
- **Analytics Dashboard**: Visualize fleet statistics and metrics: **Analytics Dashboard**: Visualize fleet statistics and metrics
  - Evidence: README.md#Features
- **Device Simulation**: Test with simulated devices for development and testing: **Device Simulation**: Test with simulated devices for development and testing
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, Python, JavaScript, CSS, SCSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/api-graphql, @aws-amplify/ui-react, @aws-lambda-powertools/commons, @aws-lambda-powertools/logger, @aws-lambda-powertools/metrics, @aws-lambda-powertools/tracer, @aws-sdk/client-cloudfront, @aws-sdk/client-cloudwatch, @aws-sdk/client-dynamodb, @aws-sdk/client-iot, @aws-sdk/client-iot-data-plane, @aws-sdk/client-lambda, @aws-sdk/client-ssm, @aws-sdk/lib-dynamodb, @aws-sdk/util-dynamodb, @babel/plugin-transform-class-properties, @babel/plugin-transform-object-rest-spread, @bfw/shared, @cloudscape-design/code-view, @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @eslint/js, @graphql-codegen/cli, @graphql-codegen/typed-document-node, @graphql-codegen/typescript, @graphql-codegen/typescript-operations, @jest/globals, @swc/core, @swc/jest, @types/aws-lambda, @types/git-branch, @types/lodash, @types/node, @types/react, @types/react-dom, @types/semver, @typescript-eslint/parser, @vitejs/plugin-react-swc, amplify-codegen, aws-amplify, aws-cdk, aws-cdk-lib, aws-lambda, aws-sdk-client-mock, aws-sdk-client-mock-jest, awscrt, awsiot, awsiotsdk, axios, boto3, botocore, cdk-nag, constructs, core-js, esbuild, eslint, eslint-config-prettier, eslint-plugin-prettier, eslint-plugin-react, eslint-plugin-react-hooks, eslint-plugin-react-refresh, git-branch, glob, globals, graphql, graphql-config, jest, jest-junit, lodash, prettier, pyyaml, react, react-dom, react-router-dom, requests, retry-as-promised, rimraf, rxjs, sass-embedded, semver, tsx, typescript, typescript-eslint, vite
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: shared/src/appsync/index.ts, shared/src/index.ts, backend/app.ts, backend/config/index.ts

## Setup and usage

- Installation: 1. Clone the repository:
- Installation: git clone https://github.com/awslabs/device-monitor
- Installation: 2. Install dependencies:
- Installation: 2. Run the device simulator:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/device-monitor/blob/main/README.md
- README SHA: c75246ebc038b3521a874fb33da5d9d6dc7899a0
- Manifests: package.json, backend/package.json, device-simulator/requirements.txt, shared/package.json, web-app/package.json, backend/custom-resources/defender-profile/requirements.txt
- Sampled source files: shared/src/appsync/index.ts, shared/src/index.ts, backend/app.ts, backend/config/index.ts
- Git tree state: captured
- Evidence fingerprint: 64a12c02a74e982d2a66fc53dc307ae76bca342c14b3abc46e78091a0796752b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
