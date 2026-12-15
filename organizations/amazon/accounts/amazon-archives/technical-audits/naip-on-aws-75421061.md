# amazon-archives/naip-on-aws

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/naip-on-aws
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-15T09:44:59+00:00

## Project purpose

﻿# NAIP on AWS viewer

## Why this project is used

NAIP on AWS is a web application that uses Amazon S3, Amazon API Gateway, and AWS Lambda to create an infinitely scalable interface to share NAIP imagery publicly and control egress costs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: async, aws-sdk, brfs, csv-parse, handlebars, lodash, serverless-client-s3, serverless-optimizer-plugin
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: restApi/lib/index.js, restApi/lib/helpers.js, restApi/lib/throttle.js, restApi/lib/updater.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/naip-on-aws/blob/master/README.md
- README SHA: b0f5e6601b1a780533f87fd0153164910816ba10
- Manifests: package.json
- Sampled source files: restApi/lib/index.js, restApi/lib/helpers.js, restApi/lib/throttle.js, restApi/lib/updater.js
- Git tree state: captured
- Evidence fingerprint: 98ff93e847f0d2266da5144de533be1043c09bd273bdf60e9ed774bfd5bf08dd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
