# aws/aws-lambda-nodejs-runtime

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-lambda-nodejs-runtime
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:04:58+00:00

## Project purpose

> [!WARNING] > This repository contains the source and build definition of an AWS Lambda Node.js runtime image. Our intent is to provide transparency into how AWS builds its runtimes. Right now, the runtimes we actually ship come from a separate build process, and may differ slightly from the ones produced by this repo. But our direction of travel is to bring them into alignment, and for this repo to become the source of truth for Lambda-managed Node.js runtimes. > > The output is a container image which holds everything a Node.js function needs to run on Lambda.

## Why this project is used

Source and build definition of the AWS Lambda Node.js runtime image

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Dockerfile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-lambda, @aws/durable-execution-sdk-js, aws-lambda-ric
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: base/lambda-entrypoint.sh, build.sh, runtimes/nodejs26.x/resolve-tls-profile.sh, runtimes/nodejs26.x/sdk/update.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security tests: node test/run.mjs lambda-runtime/image:nodejs26.x-mainline-arm64 linux/arm64 test/security-cases.json
- Security tests: The smoke tests run CommonJS and ES module handlers, use the bundled SDK through require and
- Security tests: import, and import an ES module from a layer.
- Security tests: The security tests check that:
- Security tests: - the algorithms OpenSSL is configured without are unavailable, with and without the legacy
- Security tests: provider, TLS 1.2 is the minimum version, and no weak TLS cipher is offered;
- Security tests: - node is position-independent with full RELRO, a non-executable stack and stack protection,
- Security tests: and no shipped library has an executable stack;

## Evidence and provenance

- README: https://github.com/aws/aws-lambda-nodejs-runtime/blob/main/README.md
- README SHA: 2c388d152a8039a567b2691c43757c0318c0180d
- Manifests: Dockerfile, test/Dockerfile, test/integration/Dockerfile, test/integration/package.json, runtimes/nodejs26.x/durable/package.json, runtimes/nodejs26.x/ric/package.json
- Sampled source files: base/lambda-entrypoint.sh, build.sh, runtimes/nodejs26.x/resolve-tls-profile.sh, runtimes/nodejs26.x/sdk/update.sh
- Git tree state: captured
- Evidence fingerprint: b56f2443931eb0e2e6b6714f75529a7147cb66c12d1ce62ae71915bffcf49a6e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
