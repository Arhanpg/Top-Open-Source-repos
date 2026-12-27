# aws/firelens-datajet

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/firelens-datajet
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:01:17+00:00

## Project purpose

Route test data to Fluent Bit flexibly. This system can be run locally with a local Fluent Bit process or compiled to a docker image and run with a sidecar aws-for-fluent-bit container.

## Why this project is used

Route test data to Fluent Bit flexibly

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: EJS, JavaScript, TypeScript, Lua, Shell, Dockerfile, Makefile, Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-cloudwatch, @aws-sdk/client-ecs, @aws-sdk/client-s3, @types/aws-sdk, @types/express, @types/handlebars, @types/luxon, @types/mustache, @types/node, aws-sdk, dotenv, express, fast-csv, fluent-logger, fs-reverse, handlebars, highwayhash, luxon, meow, mustache, node-fetch, octokit, s3-sync-client, simple-git, ts-node, typescript, winston
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: apps/mountebank-mock/mountebank-source/src/models/http/index.js, apps/mountebank-mock/mountebank-source/src/models/https/index.js, apps/mountebank-mock/mountebank-source/src/models/smtp/index.js, apps/mountebank-mock/mountebank-source/src/models/tcp/index.js

## Setup and usage

- Prerequisite Installation Instructions for Amazon Linux: To install NodeJS on Amazon Linux, use the following commands

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/firelens-datajet/blob/main/readme.md
- README SHA: cbfb23e7ef882cdb2a00a2b89ac83dd65493cc79
- Manifests: Dockerfile, Makefile, package.json, apps/contribution-report/package.json, apps/firelens-stability/package.json, apps/magic-mirror/Dockerfile
- Sampled source files: apps/mountebank-mock/mountebank-source/src/models/http/index.js, apps/mountebank-mock/mountebank-source/src/models/https/index.js, apps/mountebank-mock/mountebank-source/src/models/smtp/index.js, apps/mountebank-mock/mountebank-source/src/models/tcp/index.js
- Git tree state: captured
- Evidence fingerprint: c75c84fd848027c538ff5a20f20290ec145748834f8ebbbd8806b9d7fd8efca5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
