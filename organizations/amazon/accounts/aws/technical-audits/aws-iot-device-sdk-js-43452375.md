# aws/aws-iot-device-sdk-js

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-iot-device-sdk-js
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:30:40+00:00

## Project purpose

A new AWS IoT Device SDK is now available. It is a complete rework, built to improve reliability, performance, and security. We invite your feedback!

## Why this project is used

SDK for connecting to AWS IoT from a device using JavaScript/Node.js

## Core features

- The AWS SDK for JavaScript allows you to install only the features you use in your application. In order to use this feature when preparing a browser bundle, fi: The AWS SDK for JavaScript allows you to install only the features you use in your application. In order to use this feature when preparing a browser bundle, first you'll need to remove any existing bundle that you've already created:
  - Evidence: README.md#Eliminate unused features from the AWS SDK
- Define the AWS features your application uses as a comma-separated list in the AWS_SERVICES environment variable. For example, the MQTT Explorer example uses on: Define the AWS features your application uses as a comma-separated list in the AWS_SERVICES environment variable. For example, the MQTT Explorer example uses only AWS Cognito Identity, so to create a bundle containing only this feature, do:
  - Evidence: README.md#Eliminate unused features from the AWS SDK
- Create the browser app and bundle, e.g. for the MQTT Explorer example, do:: Create the browser app and bundle, e.g. for the MQTT Explorer example, do:
  - Evidence: README.md#Eliminate unused features from the AWS SDK

## Technology stack

- Languages: JavaScript, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @httptoolkit/websocket-stream, aws-iot-device-sdk, aws-sdk, blessed, blessed-contrib, crypto-js, gulp, gulp-beautify, gulp-concat, gulp-coverage, gulp-jscs, gulp-jshint, gulp-mocha, jshint, jshint-stylish, minimist, mqtt, rewire, sinon, webpack
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: browser/index.js, device/index.js, index.js, jobs/index.js

## Setup and usage

- Installation: **NOTE:** AWS IoT Node.js SDK will only support Node version 8.17 or above.
- Installation: You can check your node version by
- Installation: npm install aws-iot-device-sdk
- Installation: Installing from github:
- Installation: git clone https://github.com/aws/aws-iot-device-sdk-js.git
- Installation: cd aws-iot-device-sdk-js

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-iot-device-sdk-js/blob/master/README.md
- README SHA: 29d2ff7af384d1aa6d7a3fc663128a1a737a5a0c
- Manifests: package.json, browser/package.json, examples/temperature-control/package.json, examples/browser/mqtt-webpack/package.json
- Sampled source files: browser/index.js, device/index.js, index.js, jobs/index.js
- Git tree state: captured
- Evidence fingerprint: 6cadebef3e09e4b594aba567adc76cd966e0f5d348175e743f261bdf30a073ee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
