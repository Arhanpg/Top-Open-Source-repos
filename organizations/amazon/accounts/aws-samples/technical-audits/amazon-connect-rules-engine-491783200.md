# aws-samples/amazon-connect-rules-engine

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-connect-rules-engine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:35:00+00:00

## Project purpose

This project aims to deliver an engine sitting on top of Amazon Connect which has the capability to build a hyper-personalised IVR (DTMF and NLU) experience for your customers across voice and chat channels.

## Why this project is used

Rules Engine for Amazon Connect  aims to deliver an engine sitting on top of Amazon Connect which has the capability to build a hyper-personalised IVR experience for customers.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Handlebars, HTML, Shell, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, aws-sdk-mock, axios, chai, handlebars, lru-cache, mocha, moment, moment-timezone, node-gzip, nyc, papaparse, rewire, serverless, serverless-prune-plugin, sinon, sprintf-js, uuid, weighted
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: web/js/app.js, env/example.sh, lambda/BackupRulesetsAndTests.js, lambda/BatchInferenceRunner.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security controls and review: Prior to any production deployment, AWS recommends undertaking an internal customer security review and risk assessment which considers your organisation's data classification and the logging, storage and necessary security controls based on the sensitivity of capured and loaded data.
- Security controls and review: Things to consider include but are not limited to:
- Security controls and review: - Logging of PII data to AWS CloudWatch in integration AWS Lambda functions
- Security controls and review: - Consideration of your organisation's data classification and how this matches data captured from your customers and loaded through integration functions
- Security controls and review: - The potential need for encryption at rest for stored customer information in the temporary Amazon DynamoDB state table

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-connect-rules-engine/blob/main/README.md
- README SHA: b69ed3a6fae408296f5bd4237cf799643a25f7ba
- Manifests: package.json, lex/package.json
- Sampled source files: web/js/app.js, env/example.sh, lambda/BackupRulesetsAndTests.js, lambda/BatchInferenceRunner.js
- Git tree state: captured
- Evidence fingerprint: dbc698cf432fabc73d0c21d15aa17a6bdda68885a9294485eec811aba85965a0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
