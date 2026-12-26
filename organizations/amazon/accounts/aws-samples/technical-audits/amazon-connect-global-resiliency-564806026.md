# aws-samples/amazon-connect-global-resiliency

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-global-resiliency
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:21:52+00:00

## Project purpose

>**BE AWARE:** This code base is an Open Source starter project designed to provide a demonstration and a base to start from for specific use cases. It should not be considered fully Production-ready. If you plan to deploy and use this in a Production environment please review the Using this in Production section at the end for some additional guidance.

## Why this project is used

Starter project to create a dashboard to interact with Amazon Connect Global Resiliency APIs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, TypeScript, Python, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-amplify/api-rest, @aws-amplify/auth, @aws-amplify/ui-components, @aws-amplify/ui-react, @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-authorizers-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @aws-sdk/client-ssm, @babel/core, @babel/plugin-transform-runtime, @babel/preset-env, @babel/preset-react, @babel/runtime, @types/node, aws-amplify, aws-cdk, aws-cdk-lib, aws-northstar, aws-sdk, babel-loader, cdk-nag, clean-webpack-plugin, constructs, crypto-browserify, css-loader, esbuild, eslint, eslint-config-standard, eslint-plugin-import, eslint-plugin-n, eslint-plugin-promise, eslint-plugin-react, html-webpack-plugin, jest, process, react, react-dom, react-router-dom, source-map-support, stream-browserify, style-loader, ts-jest, ts-node, typescript, webpack, webpack-cli, webpack-dev-server, webpack-merge
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: webapp/src/App.js, webapp/src/index.js, cdk-stacks/lambdas/lib/AuthUtility.js, cdk-stacks/lambdas/lib/CommonUtility.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Key limitations: - Once an instance has been replicated it will be empty. You will need to use the AWS Console (and Amazon Connect console) to configure it..
- Key limitations: - You cannot claim new numbers from the dashboard, only move them into and out of your traffic distribution group.
- Key limitations: - You cannot associate numbers to queues from the dashboard, please ensure any phone numbers moved to your traffic distribution groups are associated to queues on both instances through the standard Amazon Connect dashboard.
- Key limitations: - Certain actions can only be taken on the source Connect instance and not on the replica created from it, for instance adding TDGs and assigning numbers to a TDG. This is a limitation of the APIs themselves.
- Key limitations: Please ensure that you have all your configuration set up prior to needing failover.
- Key limitations: Check the docs for more details on specific operations.
- Key limitations: (NOTE: you **can** distribute traffic between instances from either instance).
- Key limitations: > This application MUST be deployed into **both regions** where your linked Amazon Connect instances are. This is necessary for a failover situation where you might not be able to access one of the environments.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-global-resiliency/blob/main/README.md
- README SHA: c7205e78dcfed32678cabd06ed8a27ac9e057c93
- Manifests: cdk-stacks/package.json, webapp/package.json, cdk-stacks/lambdas/package.json, cdk-stacks/lambda-layer/nodejs/package.json
- Sampled source files: webapp/src/App.js, webapp/src/index.js, cdk-stacks/lambdas/lib/AuthUtility.js, cdk-stacks/lambdas/lib/CommonUtility.js
- Git tree state: captured
- Evidence fingerprint: 77404d4c0a8daeaa34248d00b8f4edbe317181b130a9b9a241c02dc7d6cb28c5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
