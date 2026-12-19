# aws/aws-iot-device-sdk-js-v2

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-js-v2
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:32:32+00:00

## Project purpose

The AWS IoT Device SDK for JavaScript v2 connects your JavaScript applications and devices to the AWS IoT platform. It handles the complexities of secure communication, authentication, and device management so you can focus on your IoT solution. The SDK makes it easy to use AWS IoT services like Device Shadows, Jobs, and Fleet Provisioning.

## Why this project is used

Next generation AWS IoT Client SDK for Node.js using the AWS Common Runtime

## Core features

- Integrated service clients for AWS IoT Core services: Integrated service clients for AWS IoT Core services
  - Evidence: README.md#Features
- Secure device connections to AWS IoT Core using MQTT protocol including MQTT 5.0: Secure device connections to AWS IoT Core using MQTT protocol including MQTT 5.0
  - Evidence: README.md#Features
- Support for multiple authentication methods and connection types: Support for multiple authentication methods and connection types
  - Evidence: README.md#Features
- Support for manual publish acknowledgement for control over QoS 1 PUBACK delivery: Support for manual publish acknowledgement for control over QoS 1 PUBACK delivery
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, Python, Shell, JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-iot, @aws-sdk/credential-providers, @aws-sdk/util-utf8-browser, @types/jest, @types/jquery, @types/node, @types/puppeteer, @types/react, @types/react-dom, @types/uuid, @types/ws, aws-crt, aws-iot-device-sdk-v2, aws-sdk, babel-loader, cmake-js, css-loader, electron, events, html-webpack-plugin, jest, jest-puppeteer, jest-runtime, jquery, mini-css-extract-plugin, node-polyfill-webpack-plugin, puppeteer, react, react-dom, source-map-loader, style-loader, ts-jest, ts-loader, typedoc, typedoc-plugin-merge-modules, typescript, url, util, uuid, webpack, webpack-cli, webpack-dev-server, yargs
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/index.ts, samples/browser/pub_sub_mqtt5/index.ts, samples/node/greengrass/basic_discovery/index.ts, samples/node/greengrass/gg_ipc/artifacts/com.amazon.RpcTest/1.0.0/index.ts

## Setup and usage

- Installation: The recommended way to use the AWS IoT Device SDK for JavaScript v2 in your project is to install it from npm.
- Getting Started: To get started with the AWS IoT Device SDK for JavaScript v2:
- Getting Started: 1. **Install the SDK** - See the Installation section for installation details
- Getting Started: 2. **Choose your connection method** - The SDK supports multiple authentication methods including X.509 certificates, AWS credentials, and custom authentication. MQTT5 User Guide connection section provides more guidance
- Getting Started: 3. **Follow a complete example** - Check out the samples directory
- Getting Started: 4. **Learn MQTT5 features** - For advanced usage and configuration options, see the MQTT5 User Guide
- Getting Started: The samples provide ready-to-run code with detailed setup instructions for each authentication method and use case.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-js-v2/blob/main/README.md
- README SHA: e34750da24a781ee09e327bba67e45dc1327a24e
- Manifests: package.json, samples/browser/pub_sub_mqtt5/package.json, samples/browser/react_sample/package.json, samples/node/pub_sub_electron_node/package.json, servicetests/tests/fleet_provisioning/package.json, servicetests/tests/jobs_execution/package.json
- Sampled source files: lib/index.ts, samples/browser/pub_sub_mqtt5/index.ts, samples/node/greengrass/basic_discovery/index.ts, samples/node/greengrass/gg_ipc/artifacts/com.amazon.RpcTest/1.0.0/index.ts
- Git tree state: captured
- Evidence fingerprint: fa198b664475d383eb6c46836c5cb32eaa7eb101e2f525d3ccb32c577dacf7aa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
