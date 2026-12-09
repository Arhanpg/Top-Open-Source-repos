# amazon-archives/aws-service-catalog-react-components

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-service-catalog-react-components
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:36:36+00:00

## Project purpose

React components to display, provision and terminate products from an AWS Service Catalog.

## Why this project is used

React components to display, provision and terminate products from an AWS Service Catalog.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @babel/core, @babel/plugin-proposal-class-properties, @babel/plugin-proposal-object-rest-spread, @babel/plugin-transform-react-jsx, @babel/preset-env, @babel/preset-react, aws-amplify, aws-amplify-react, aws-sdk, aws-service-catalog-react-components, babel-jest, babel-loader, bootstrap, css-loader, enzyme, enzyme-adapter-react-16, enzyme-to-json, jest, jest-cli, prop-types, react, react-bootstrap, react-dom, react-notifications, react-scripts, uuid, webpack, webpack-cli
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: demo/src/App.js, demo/src/index.js, src/index.js, src/Products/index.js

## Setup and usage

- Installation: npm install --save aws-service-catalog-react-components
- Usage: The components require AWS credentials with permissions to interact with Service Catalog. We suggest to use
- Usage: AWS Amplify with Cognito to provide credentials and a login screen for your users to authenticate.
- Usage: import { Auth } from 'aws-amplify';
- Usage: import { withAuthenticator } from 'aws-amplify-react';
- Usage: SCProvisionedProducts,
- Usage: SCProvisionedDetailsModal,
- Usage: } from "aws-service-catalog-react-components";

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-service-catalog-react-components/blob/master/README.md
- README SHA: 3f3c9216b56c0b012964c4acacb862d7fed5b9a7
- Manifests: package.json, demo/package.json
- Sampled source files: demo/src/App.js, demo/src/index.js, src/index.js, src/Products/index.js
- Git tree state: captured
- Evidence fingerprint: ede9ec050f41f15f7215012c978b2f9ec1856be95a39fd23b1820246b5e15b22

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
