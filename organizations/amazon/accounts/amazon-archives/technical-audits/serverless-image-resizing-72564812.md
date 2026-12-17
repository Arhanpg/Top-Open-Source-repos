# amazon-archives/serverless-image-resizing

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/serverless-image-resizing
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:50:46+00:00

## Project purpose

See https://github.com/awslabs/serverless-image-handler instead.

## Why this project is used

ARCHIVED

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, sharp
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambda/index.js

## Setup and usage

- Usage: 1. Build the Lambda function
- Usage: The Lambda function uses [sharp][sharp] for image resizing which requires
- Usage: native extensions. In order to run on Lambda, it must be packaged on Amazon
- Usage: Linux. You can accomplish this in one of two ways:
- Usage: - Upload the contents of the lambda subdirectory to an [Amazon EC2 instance
- Usage: running Amazon Linux][amazon-linux] and run npm install, or
- Usage: - Use the Amazon Linux Docker container image to build the package using your
- Usage: local system. This repo includes Makefile that will download Amazon Linux,

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/serverless-image-resizing/blob/master/README.md
- README SHA: 43db33931a38a3b882cb1d177d55befe760aeed0
- Manifests: Dockerfile, Makefile, lambda/package.json
- Sampled source files: lambda/index.js
- Git tree state: captured
- Evidence fingerprint: fee7306f62ea1a51cca9f6c75f4248eeb6f85ec28523d60af371d2eb7c911e3b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
