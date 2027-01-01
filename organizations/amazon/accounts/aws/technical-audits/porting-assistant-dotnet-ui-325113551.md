# aws/porting-assistant-dotnet-ui

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/porting-assistant-dotnet-ui
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:45:53+00:00

## Project purpose

Porting Assistant for .NET is an analysis tool that scans .NET Framework applications and generates a .NET Core compatibility assessment, helping customers port their applications to Linux faster.

## Why this project is used

Porting Assistant for .NET is an analysis tool that scans .NET Framework applications and generates a .NET Core compatibility assessment, helping customers port their applications to Linux faster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, C#, SCSS, JavaScript, HTML, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-crypto/sha256-browser, @aws-sdk/credential-provider-node, @aws-sdk/credential-providers, @aws-sdk/node-http-handler, @aws-sdk/protocol-http, @aws-sdk/shared-ini-file-loader, @aws-sdk/signature-v4, @aws-sdk/types, @awsui/collection-hooks, @awsui/components-react, @awsui/design-tokens, @awsui/global-styles, @commitlint/cli, @commitlint/config-conventional, @porting-assistant/react, @types/classnames, @types/jest, @types/ncp, @types/node, @types/react, @types/react-dom, @types/react-redux, @types/react-router-dom, @types/redux-logger, @types/redux-mock-store, @types/semver, @types/uuid, @types/xmldom, @types/yargs, ace-builds, aws-sdk, axios, axios-retry, classnames, compare-versions, cross-env, csv-stringify, electron, electron-builder, electron-cgi, electron-is-dev, electron-log, electron-store, electron-updater, eslint-config-prettier, eslint-plugin-flowtype, eslint-plugin-simple-import-sort, git-commit-template, husky, immer, jest, jszip, lerna, lint-staged, ncp, node-sass, pidusage, prettier, re-reselect, react, react-dom, react-error-boundary, react-hook-form, react-redux, react-router-dom, react-scripts, redux, redux-logger, redux-saga, reselect, run-script-os, spectron, ts-jest, ts-node, typesafe-actions, typescript, typescript-json-schema, uuid, vis-data, vis-network, wait-on, winston, winston-daily-rotate-file, xmldom, yargs
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/react/src/store/actions/index.ts, packages/react/src/store/reducers/index.ts, packages/react/src/store/sagas/index.ts, packages/electron/src/electron-backend.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/porting-assistant-dotnet-ui/blob/main/README.md
- README SHA: 4e957526cd7259d9421019407e4bbc8dbaedd1d2
- Manifests: package.json, packages/csharp/package.json, packages/electron/package.json, packages/integration-test/package.json, packages/react/package.json
- Sampled source files: packages/react/src/store/actions/index.ts, packages/react/src/store/reducers/index.ts, packages/react/src/store/sagas/index.ts, packages/electron/src/electron-backend.ts
- Git tree state: captured
- Evidence fingerprint: 3c58dce69318fd3b1ad048e0364a6cab44591539f77a5c8095a6d64a44ccc8dd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
