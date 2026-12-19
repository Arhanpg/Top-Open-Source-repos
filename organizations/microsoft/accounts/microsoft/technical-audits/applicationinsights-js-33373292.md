# microsoft/ApplicationInsights-JS

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-JS
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T23:55:09+00:00

## Project purpose

pageTitle="Application Insights SDK JavaScript API" description="Reference doc" services="application-insights" documentationCenter=".net" />

## Why this project is used

Microsoft Application Insights SDK for JavaScript

## Core features

- A default value of none means the SDK may automatically enable this feature in the future. To explicitly prevent this, set the feature to disable using FeatureO: A default value of none means the SDK may automatically enable this feature in the future. To explicitly prevent this, set the feature to disable using FeatureOptInMode.disable.
  - Evidence: README.md#Available Feature Flags

## Technology stack

- Languages: TypeScript, JavaScript, PowerShell, HTML, CSS, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @microsoft/ai-test-framework, @microsoft/api-extractor, @microsoft/applicationinsights-analytics-js, @microsoft/applicationinsights-cfgsync-js, @microsoft/applicationinsights-channel-js, @microsoft/applicationinsights-core-js, @microsoft/applicationinsights-dependencies-js, @microsoft/applicationinsights-offlinechannel-js, @microsoft/applicationinsights-osplugin-js, @microsoft/applicationinsights-properties-js, @microsoft/applicationinsights-rollup-es5, @microsoft/applicationinsights-rollup-plugin-uglify3-js, @microsoft/applicationinsights-shims, @microsoft/dynamicproto-js, @microsoft/opentelemetry-browser, @microsoft/rush, @nevware21/grunt-eslint-ts, @nevware21/grunt-ts-plugin, @nevware21/ts-async, @nevware21/ts-utils, @opentelemetry/api, @opentelemetry/api-logs, @rollup/plugin-commonjs, @rollup/plugin-node-resolve, @rollup/plugin-replace, @types/node, @types/sinon, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, acorn, archiver, connect, eslint, eslint-plugin-security, eventemitter2, finalhandler, globby, grunt, grunt-cli, grunt-contrib-connect, grunt-contrib-copy, grunt-contrib-uglify, magic-string, pako, puppeteer, rollup, rollup-plugin-cleanup, rollup-plugin-sourcemaps, selenium-server-standalone-jar, serve-static, sinon, source-map, tslib, typedoc, typescript, whatwg-fetch
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: AISKULight/src/index.ts, channels/1ds-post-js/src/Index.ts, shared/1ds-core-js/src/Index.ts, shared/AppInsightsCore/src/index.ts

## Setup and usage

- Before Getting Started: This SDK is intended for browser environments and is not suitable for other environments, like Node.js applications.
- Before Getting Started: For instrumenting a Node.js app, the recommended SDK is the ApplicationInsights-node.js repository.
- Before Getting Started: ES3 support has been removed from the latest version (v3.x), if required [see for ES3/IE8 Support](https://microsoft.github.io/ApplicationInsights-JS/es3_Support.html
- Getting Started: 1. Create an Application Insights resource in Azure by following these instructions.
- Getting Started: 2. Grab the _Connection String_ from the resource you created in
- Getting Started: step 1. Later, you'll add it to the connectionString setting of the Application Insights JavaScript SDK.
- Getting Started: 3. Add Application Insights to your app. **There are 2 ways to do this.**
- Getting Started: - Install via NPM. Then, set up an instance of Application Insights in your app.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-JS/blob/main/README.md
- README SHA: b599055de0c49ac4004e939e343a6903ddbb12d7
- Manifests: package.json, AISKU/package.json, AISKULight/package.json, channels/1ds-post-js/package.json, channels/applicationinsights-channel-js/package.json, channels/offline-channel-js/package.json
- Sampled source files: AISKULight/src/index.ts, channels/1ds-post-js/src/Index.ts, shared/1ds-core-js/src/Index.ts, shared/AppInsightsCore/src/index.ts
- Git tree state: captured
- Evidence fingerprint: 770b1c5ddfe784cb7f1dba85d42d3c87c2b7c8ab4f8a582d503781fccb08a7ca

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
