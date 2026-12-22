# microsoft/ApplicationInsights-node.js

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ApplicationInsights-node.js
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:35:01+00:00

## Project purpose

Application Insights SDK monitors your backend services and components after you deploy them to help you discover and rapidly diagnose performance and other issues. Add this SDK to your Node.js services to include deep info about Node.js processes and their external dependencies such as database and cache services. You can use this SDK for your Node.js services hosted anywhere: your datacenter, Azure VMs and Web Apps, and even other public clouds. This solution is based on OpenTelemetry, to learn more about OpenTelemetry concepts, see the OpenTelemetry overview or OpenTelemetry FAQ.

## Why this project is used

Microsoft Application Insights SDK for Node.js

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @azure-tools/test-perf, @azure/core-auth, @azure/event-hubs, @azure/functions, @azure/identity, @azure/monitor-opentelemetry, @azure/monitor-opentelemetry-exporter, @azure/opentelemetry-instrumentation-azure-sdk, @azure/storage-blob, @opentelemetry/api, @opentelemetry/api-logs, @opentelemetry/core, @opentelemetry/exporter-logs-otlp-http, @opentelemetry/exporter-metrics-otlp-http, @opentelemetry/exporter-metrics-otlp-proto, @opentelemetry/exporter-trace-otlp-http, @opentelemetry/otlp-exporter-base, @opentelemetry/resources, @opentelemetry/sdk-logs, @opentelemetry/sdk-metrics, @opentelemetry/sdk-trace-base, @opentelemetry/sdk-trace-node, @opentelemetry/semantic-conventions, @types/long, @types/microsoft__typescript-etw, @types/mocha, @types/node, @types/semver, @types/sinon, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, applicationinsights, body-parser, bunyan, dotenv, eslint, eslint-plugin-node, express, mocha, mongodb, mysql, nock, nyc, pg, prettier, redis, rimraf, sinon, tslib, typescript, url, winston
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/declarations/contracts/index.ts, src/declarations/contracts/telemetryTypes/index.ts, src/index.ts, src/shared/util/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations of Application Insights 3.X SDK: In order to support importing version 3.X SDK as an ESM module, please follow the OpenTelemetry project's documentation on using the instrumentation hook.
- Limitations of Application Insights 3.X SDK: Consider whether this version is right for you. It *enables distributed tracing, metrics, logs* and _excludes_:
- Limitations of Application Insights 3.X SDK: - Autopopulation of User ID and Authenticated User ID when you use the Application Insights JavaScript SDK
- Limitations of Application Insights 3.X SDK: - Autopopulation of User IP (to determine location attributes)
- Limitations of Application Insights 3.X SDK: - Ability to override Operation Name
- Limitations of Application Insights 3.X SDK: - Ability to manually set User ID or Authenticated User ID
- Limitations of Application Insights 3.X SDK: - Propagating Operation Name to Dependency Telemetry
- Limitations of Application Insights 3.X SDK: > *Warning:* This SDK only works for Node.js environments. Use the Application Insights JavaScript SDK for web and browser scenarios.

## Evidence and provenance

- README: https://github.com/microsoft/ApplicationInsights-node.js/blob/main/README.md
- README SHA: 413d1375918b02ec64440072d54c2ac0784cf619
- Manifests: package.json, test/performanceTests/package.json, test/backCompatibility/node10Types/package.json, test/backCompatibility/oldTSC/package.json, test/functionalTests/runner/package.json, test/functionalTests/testApp/package.json
- Sampled source files: src/declarations/contracts/index.ts, src/declarations/contracts/telemetryTypes/index.ts, src/index.ts, src/shared/util/index.ts
- Git tree state: captured
- Evidence fingerprint: 1eeda924a6f08af8957ed8227a94fdb742921221af0fa6ceb968a2446d98e2e9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
