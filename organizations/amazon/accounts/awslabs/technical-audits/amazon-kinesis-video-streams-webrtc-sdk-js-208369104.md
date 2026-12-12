# awslabs/amazon-kinesis-video-streams-webrtc-sdk-js

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-js
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:55:07+00:00

## Project purpose

Amazon Kinesis Video Streams WebRTC SDK for JavaScript

## Why this project is used

JS SDK for interfacing with the Amazon Kinesis Video Streams Signaling Service.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-kinesis-video, @aws-sdk/client-kinesis-video-signaling, @aws-sdk/client-kinesis-video-webrtc-storage, @eslint/eslintrc, @eslint/js, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, eslint, eslint-config-prettier, eslint-plugin-kvs-webrtc, eslint-plugin-prettier, fork-ts-checker-webpack-plugin, isomorphic-webcrypto, jest, jest-environment-jsdom, jsdom, license-webpack-plugin, prettier, terser-webpack-plugin, ts-jest, ts-loader, tslib, typescript, webpack, webpack-cli, webpack-dev-server, webpack-merge, ws
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, aws-sdk-build/index.js, eslint/index.js, src/fips.spec.ts

## Setup and usage

- Getting Started: You can start by trying out the SDK with a webcam on the example WebRTC test page.
- Getting Started: It is also recommended to develop familiarity with the WebRTC protocols and KVS Signaling Channel APIs. See the following resources:
- Getting Started: * KVS WebRTC Developer Guide
- Getting Started: * KVS API Reference Guide
- Getting Started: The first step in using the SDK in your own application is to follow the Installing instructions above to install the SDK.
- Getting Started: From there, see the Usage section below for guidance on using the SDK to build a WebRTC application.
- Getting Started: Also refer to the examples directory for examples on how to write an end-to-end WebRTC application that uses the SDK.
- Usage: This section demonstrates how to use this SDK along with the AWS SDK for JS (version 2.585.0+) to build a web-based viewer application.

## Limitations and caveats

- Compatibility: The SDK is supported in the following browsers / environments:
- Compatibility: | Chrome | Edge | Firefox | IE | Safari | Android Webview | Android Chrome | iOS Safari | NodeJS |
- Compatibility: | ------ | ---- | ------- | --- | ------ | --------------- | -------------- | ---------- | ------ |
- Compatibility: | 52 | 12 | 36 | No | 11 | 53 | 52 | 11 | 8 |
- Compatibility: To increase WebRTC API compatibility between different browsers, it's highly recommended to use adapter.js.
- Compatibility: Following is a quote from adapter.js docs:
- Compatibility: > adapter.js is a shim to insulate apps from spec changes and prefix differences in WebRTC.
- Compatibility: The prefix differences are mostly gone these days but differences in behaviour between browsers remain.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-video-streams-webrtc-sdk-js/blob/master/README.md
- README SHA: c0b65d1988fe55bf05612da5d5f17879d4582997
- Manifests: package.json, aws-sdk-build/package.json, eslint/package.json
- Sampled source files: src/index.ts, aws-sdk-build/index.js, eslint/index.js, src/fips.spec.ts
- Git tree state: captured
- Evidence fingerprint: 96c2c8ff93032a23fff935affba1782c3fd3317b17c0a131baa7a7e108519220

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
