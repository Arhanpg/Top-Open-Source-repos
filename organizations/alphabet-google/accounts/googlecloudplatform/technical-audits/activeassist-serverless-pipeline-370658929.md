# GoogleCloudPlatform/activeassist-serverless-pipeline

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/activeassist-serverless-pipeline
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T08:48:30+00:00

## Project purpose

This repository contains the code to build a serverless pipeline to fetch and process Active Assist recommendations based pre-configured business rules. It demonstrates a workflow where a sample notification in Slack is generated for a sample recommendation. The repository also has sample code that demonstrates how a role recommendation can be auto applied.

## Why this project is used

This repository contains the code to build a serverless pipeline to fetch and process Active Assist recommendations based pre-configured business rules. It demonstrates a workflow where a sample notification in Slack is generated for a sample recommendation. The repository also has sample code that demonstrates how a role recommendation can be auto applied.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @google-cloud/firestore, @google-cloud/pubsub, eslint, eslint-config-google, express, googleapis, jsonpatch, node-fetch
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: recommendation-collector/db.js, recommendation-collector/main.js, recommendation-collector/publisher.js, recommendation-collector/recommender.js

## Setup and usage

- Quickstart: Clone this repository
- Quickstart: git clone https://github.com/GoogleCloudPlatform/activeassist-serverless-pipeline.git
- Quickstart: Follow the walkthrough in the tutorial associated with the example for
- Quickstart: configuration details of Cloud platform products used by this pipeline.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/activeassist-serverless-pipeline/blob/main/README.md
- README SHA: fa729cf643a3ee07adcfa1f10dd36f33164bce5f
- Manifests: recommendation-collector/Dockerfile, recommendation-collector/package.json, recommendation-rules-engine/Dockerfile, recommendation-rules-engine/package.json
- Sampled source files: recommendation-collector/db.js, recommendation-collector/main.js, recommendation-collector/publisher.js, recommendation-collector/recommender.js
- Git tree state: captured
- Evidence fingerprint: c961725fff0099a18786a76cef18358253b6eefdc519305cae234154c71ec066

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
