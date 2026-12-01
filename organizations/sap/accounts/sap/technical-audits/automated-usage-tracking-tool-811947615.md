# SAP/automated-usage-tracking-tool

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/automated-usage-tracking-tool
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:45:41+00:00

## Project purpose

The Automated Usage Tracking Tool is designed to help developers track user interactions within their JavaScript and TypeScript applications using SAP Customer Data Cloud.

## Why this project is used

Automated usage tracking tool is a user-centric data collection tool, using a Customer Data Cloud tenant, that tracks the usage of CX IAS's automation tools.

## Core features

- **Consent Management**: The tool provides built-in methods to request user consent for tracking, ensuring compliance with privacy regulations.: **Consent Management**: The tool provides built-in methods to request user consent for tracking, ensuring compliance with privacy regulations.
  - Evidence: README.md#Key features
- **Feature Usage Tracking**: Easily track how often specific features of your application are used.: **Feature Usage Tracking**: Easily track how often specific features of your application are used.
  - Evidence: README.md#Key features
- **Customizable Storage**: Optionally specify a custom storage name for tracking data.: **Customizable Storage**: Optionally specify a custom storage name for tracking data.
  - Evidence: README.md#Key features
- **Web and CLI Support**: The tool supports both web and command-line interface (CLI) applications.: **Web and CLI Support**: The tool supports both web and command-line interface (CLI) applications.
  - Evidence: README.md#Key features
- **Theme Support**: For web applications, you can apply the sap_horizon theme to the consent dialog for a consistent look and feel.: **Theme Support**: For web applications, you can apply the sap_horizon theme to the consent dialog for a consistent look and feel.
  - Evidence: README.md#Key features

## Technology stack

- Languages: TypeScript, CSS, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @angular-devkit/build-angular, @angular/animations, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @babel/cli, @babel/core, @babel/preset-env, @sap_oss/automated-usage-tracking-tool, @types/jasmine, @types/node, @types/node-fetch, @types/uuid, @vitest/coverage-v8, core-js, dotenv, eslint, globals, jasmine-core, jsdom, karma, karma-chrome-launcher, karma-coverage, karma-jasmine, karma-jasmine-html-reporter, mock-stdin, prettier, rxjs, ts-node, tslib, typescript, uuid, vitest, webpack, webpack-cli, zone.js
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cli/index.ts, src/web/index.ts, src/aoa/aoaClient.test.ts, src/aoa/aoaClient.ts

## Setup and usage

- Track Usages: Track usages of your application features.
- Track Usages: **Note**: If the consent was not granted, the usage will not be tracked (no extra validations needed).
- Track Usages: await trackingTool.trackUsage({
- Track Usages: toolName: [toolName],
- Track Usages: featureName: [featureName], // Optional
- Track Usages: actualEffortReduction: [days], // Optional - overrides the registry default
- Usage Examples: In the /examples folder there are available examples of Javascript and Typescript Web and CLI client apps using the tool.

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/automated-usage-tracking-tool/blob/main/README.md
- README SHA: dd65b6f527882f1dc3a4037d192298036c8fcc28
- Manifests: package.json, examples/javascript-cli-client/package.json, examples/javascript-web-client/package.json, examples/typescript-cli-client/package.json, examples/typescript-web-client/package.json
- Sampled source files: src/cli/index.ts, src/web/index.ts, src/aoa/aoaClient.test.ts, src/aoa/aoaClient.ts
- Git tree state: captured
- Evidence fingerprint: e490015bfc910d1f943c7d9e58b76affd5b1feb3eb00b9cbf25d086f4c6b3aa6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
