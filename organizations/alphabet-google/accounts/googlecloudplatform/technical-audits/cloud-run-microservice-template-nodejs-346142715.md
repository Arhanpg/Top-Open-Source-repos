# GoogleCloudPlatform/cloud-run-microservice-template-nodejs

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-microservice-template-nodejs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:47:46+00:00

## Project purpose

A template repository for a Cloud Run microservice, written in Node.js.

## Why this project is used

Microservice template for Cloud Run

## Core features

- **Express**: Web server framework: **Express**: Web server framework
  - Evidence: README.md#Features
- **Buildpack support** Tooling to build production-ready container images from source code and without a Dockerfile: **Buildpack support** Tooling to build production-ready container images from source code and without a Dockerfile
  - Evidence: README.md#Features
- **Dockerfile**: Container build instructions, if needed to replace buildpack for custom build: **Dockerfile**: Container build instructions, if needed to replace buildpack for custom build
  - Evidence: README.md#Features
- **SIGTERM handler**: Catch termination signal for cleanup before Cloud Run stops the container: **SIGTERM handler**: Catch termination signal for cleanup before Cloud Run stops the container
  - Evidence: README.md#Features
- **Service metadata**: Access service metadata, project Id and region, at runtime: **Service metadata**: Access service metadata, project Id and region, at runtime
  - Evidence: README.md#Features
- **Local development utilities**: Auto-restart with changes and prettify logs: **Local development utilities**: Auto-restart with changes and prettify logs
  - Evidence: README.md#Features
- **Structured logging w/ Log Correlation** JSON formatted logger, parsable by Cloud Logging, with automatic correlation of container logs to a request log.: **Structured logging w/ Log Correlation** JSON formatted logger, parsable by Cloud Logging, with automatic correlation of container logs to a request log.
  - Evidence: README.md#Features
- **Unit and System tests** Basic unit and system tests setup for the microservice: **Unit and System tests** Basic unit and system tests setup for the microservice
  - Evidence: README.md#Features

## Technology stack

- Languages: JavaScript, Shell, Dockerfile, Procfile
- Frameworks/libraries: Unknown / not established
- Dependency names: eslint, eslint-config-google, express, gcp-metadata, google-auth-library, got, mocha, nodemon, pino, pino-http, supertest
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.js, index.js, eslint.config.js, utils/logging.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-microservice-template-nodejs/blob/main/README.md
- README SHA: b6e902998e13d5cf3696a958c8cd77ff6378a777
- Manifests: Dockerfile, package.json
- Sampled source files: app.js, index.js, eslint.config.js, utils/logging.js
- Git tree state: captured
- Evidence fingerprint: 1cae83d469ac7db5634b2ac6af3322c8e94b07c9cfc64dab2abb93fa30d1e500

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
