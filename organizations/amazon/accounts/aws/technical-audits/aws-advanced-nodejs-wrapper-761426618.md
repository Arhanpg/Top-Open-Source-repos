# aws/aws-advanced-nodejs-wrapper

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-advanced-nodejs-wrapper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:20:32+00:00

## Project purpose

The wrapper is complementary to an existing NodeJS driver and aims to extend the functionality of the driver to enable applications to take full advantage of the features of clustered databases such as Amazon Aurora. In other words, the AWS Advanced NodeJS Wrapper does not connect directly to any database, but enables support of AWS and Aurora functionalities on top of an underlying NodeJS driver of the user's choice.

## Why this project is used

The AWS Advanced NodeJS Wrapper is complementary to an existing NodeJS driver and aims to extend the functionality of the driver to enable applications to take full advantage of the features of clustered databases such as Amazon Aurora.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Java, HTML, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-rds, @aws-sdk/client-secrets-manager, @aws-sdk/client-sts, @aws-sdk/client-xray, @aws-sdk/credential-providers, @aws-sdk/rds-signer, @babel/cli, @babel/core, @babel/node, @opentelemetry/api, @opentelemetry/context-async-hooks, @opentelemetry/exporter-metrics-otlp-grpc, @opentelemetry/exporter-trace-otlp-grpc, @opentelemetry/id-generator-aws-xray, @opentelemetry/instrumentation-aws-sdk, @opentelemetry/instrumentation-http, @opentelemetry/propagator-aws-xray, @opentelemetry/resources, @opentelemetry/sdk-metrics, @opentelemetry/sdk-node, @opentelemetry/semantic-conventions, @prisma/client, @prisma/driver-adapter-utils, @smithy/types, @types/jest, @types/lodash, @types/node, @types/node-fetch, @types/pg, @types/tough-cookie, @typescript-eslint/eslint-plugin, ascii-table, async-mutex, aws-advanced-nodejs-wrapper, aws-xray-sdk, axios, axios-cookiejar-support, babel-plugin-transform-rewrite-imports, benny, copyfiles, cross-env, dotenv, entities, eslint, eslint-config-prettier, eslint-plugin-header, eslint-plugin-prettier, generate-license-file, globals, http-cookie-agent, jest-html-reporter, libpg-query, lint-staged, mysql2, node-fetch, pg, prettier, prisma, querystring, rimraf, tough-cookie, toxiproxy-node-client, ts-jest, ts-mockito, ts-node, tsx, typescript, util, winston, xlsx
- Build/package tools: Gradle Kotlin build file, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: common/lib/index.ts, mysql/lib/index.ts, pg/lib/index.ts, index.ts

## Setup and usage

- Getting Started: For more information on how to download the AWS Advanced NodeJS Wrapper, minimum requirements to use it,
- Getting Started: and how to integrate it within your project and with your NodeJS driver of choice, please visit the
- Getting Started: Getting Started page.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-advanced-nodejs-wrapper/blob/main/README.md
- README SHA: cb0352c783b0c74126eada5dee72e8e05a5c4962
- Manifests: package.json, examples/javascript_example/package.json, examples/prisma_example/package.json, examples/typescript_example/package.json, tests/integration/host/build.gradle.kts
- Sampled source files: common/lib/index.ts, mysql/lib/index.ts, pg/lib/index.ts, index.ts
- Git tree state: captured
- Evidence fingerprint: 0a6b07f176a2cfc7ae47430a7dbf0057168af6315fc5d9221cdf9fc243640c88

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
