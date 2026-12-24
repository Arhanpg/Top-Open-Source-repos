# awslabs/aws-embedded-metrics-node

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-embedded-metrics-node
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:58:44+00:00

## Project purpose

Generate CloudWatch Metrics embedded within structured log events. The embedded metrics will be extracted so you can visualize and alarm on them for real-time incident detection. This allows you to monitor aggregated values while preserving the detailed event context that generated them.

## Why this project is used

Amazon CloudWatch Embedded Metric Format Client Library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudwatch, @datastructures-js/heap, @faker-js/faker, @types/faker, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-embedded-metrics, eslint, eslint-config-prettier, eslint-plugin-prettier, jest, koa, node-notifier, npm-pack-zip, prettier, ts-jest, typescript, y18n
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.ts, src/config/__tests__/EnvironmentConfigurationProvider.test.ts, src/config/Configuration.ts, src/config/EnvironmentConfigurationProvider.ts

## Setup and usage

- Installation: npm install aws-embedded-metrics
- Installation: > Versions 4.1.1+, 3.0.2+, 2.0.7+ are required for usage in Lambda with JSON log format. Using previous versions in such Lambda environments will lead to metric loss.
- Usage: To get a metric logger, you can either decorate your function with a metricScope, or manually create and flush the logger.
- Usage: Using the metricScope decorator without function parameters:
- Usage: const { metricScope, Unit, StorageResolution } = require("aws-embedded-metrics");
- Usage: const myFunc = metricScope(metrics =>
- Usage: metrics.putDimensions({ Service: "Aggregator" });
- Usage: metrics.putMetric("ProcessingLatency", 100, Unit.Milliseconds, StorageResolution.Standard);

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-embedded-metrics-node/blob/master/README.md
- README SHA: 96612952bbbb774504bf2ae1a5f485ce0218b2bc
- Manifests: package.json, examples/agent/package.json, examples/ecs-firelens/Dockerfile, examples/ecs-firelens/package.json, examples/eks/Dockerfile, examples/eks/package.json
- Sampled source files: src/index.ts, src/config/__tests__/EnvironmentConfigurationProvider.test.ts, src/config/Configuration.ts, src/config/EnvironmentConfigurationProvider.ts
- Git tree state: captured
- Evidence fingerprint: d11e1fd5a9951337affe60395750beb0940f8c6517eb5304c345c170be114b44

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
