# amazon-archives/aws-vpc-flow-log-appender

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/aws-vpc-flow-log-appender
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:06:02+00:00

## Project purpose

aws-vpc-flow-log-appender is a sample project that enriches AWS VPC Flow Log data with additional information, primarily the Security Groups associated with the instances to which requests are flowing.

## Why this project is used

Sample code to append additional information (e.g. Security Group IDs and geolocation data) to VPC Flow Logs for analysis in Elasticsearch.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk, axios, jmespath, lodash.find
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: decorator/index.js, ingestor/index.js, decorator/geocode.js

## Setup and usage

- Getting Started: To get started, clone this repository locally:
- Getting Started: $ git clone https://github.com/awslabs/aws-vpc-flow-log-appender
- Getting Started: The repository contains CloudFormation templates and source code to deploy and run the sample application.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/aws-vpc-flow-log-appender/blob/master/README.md
- README SHA: f3be1a353313d5fe15374c8550049794b8f31b25
- Manifests: decorator/package.json, ingestor/package.json
- Sampled source files: decorator/index.js, ingestor/index.js, decorator/geocode.js
- Git tree state: captured
- Evidence fingerprint: 0302a4f228c50614043c3ecefcaa0f4d9e3815309889e10f5f195e4d8a0ce8d2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
