# awslabs/aws-mobile-appsync-sdk-js

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-mobile-appsync-sdk-js
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:33:56+00:00

## Project purpose

> **⚠️ Maintenance Mode:** The AWS AppSync Apollo links (V3 and V4) are in Maintenance Mode. This means we will continue to include updates to ensure compatibility with backend services and security. No new features will be introduced.

## Why this project is used

JavaScript library files for Offline, Sync, Sigv4. includes support for React Native

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @apollo/client, @aws-crypto/sha256-js, @aws-sdk/types, @aws-sdk/util-hex-encoding, @redux-offline/redux-offline, @swc/core, @types/graphql, @types/jest, @types/node, @types/uuid, @types/zen-observable, aws-appsync-auth-link, aws-appsync-subscription-link, debug, graphql, graphql-tag, jest, lerna, node-fetch, rxjs, ts-jest, tsup, typescript, url, uuid, vite, webpack, webpack-cli, zen-observable-ts
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: integration-tests/webpack-app/src/index.js, packages/aws-appsync-auth-link/src/index.ts, packages/aws-appsync-auth-link/src/signer/index.ts, packages/aws-appsync-subscription-link/src/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- React Native Compatibility: When using this library with React Native, you need to ensure you are using the correct version of the library based on your version of React Native. Take a look at the table below to determine what version to use.
- React Native Compatibility: | aws-appsync version | Required React Native Version |
- React Native Compatibility: | --------------------- | ----------------------------- |
- React Native Compatibility: If you are using React Native 0.60 and above, you also need to install @react-native-community/netinfo and @react-native-community/async-storage:
- React Native Compatibility: npm install --save @react-native-community/netinfo@5.9.4 @react-native-community/async-storage
- React Native Compatibility: yarn add @react-native-community/netinfo@5.9.4 @react-native-community/async-storage
- React Native Compatibility: If you are using React Native 0.60+ for iOS, run the following command as an additional step:

## Evidence and provenance

- README: https://github.com/awslabs/aws-mobile-appsync-sdk-js/blob/master/README.md
- README SHA: 8088c146824247aaa46e75f8ad82246e0fc9aa90
- Manifests: package.json, integration-tests/package.json, integration-tests/vite-app/package.json, integration-tests/webpack-app/package.json, packages/aws-appsync-auth-link/package.json, packages/aws-appsync-subscription-link/package.json
- Sampled source files: integration-tests/webpack-app/src/index.js, packages/aws-appsync-auth-link/src/index.ts, packages/aws-appsync-auth-link/src/signer/index.ts, packages/aws-appsync-subscription-link/src/index.ts
- Git tree state: captured
- Evidence fingerprint: 379fb6f3d9ac56175eb9d925e5c1ffc60b45f8ab346925364fec0391a04c55d8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
