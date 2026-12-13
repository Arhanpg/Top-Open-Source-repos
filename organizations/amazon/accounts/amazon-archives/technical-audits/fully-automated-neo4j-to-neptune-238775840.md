# amazon-archives/fully-automated-neo4j-to-neptune

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/fully-automated-neo4j-to-neptune
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:00:42+00:00

## Project purpose

This AWS CDK app helps you migrate the simple Neo4j movies graph database to Amazon Neptune in a hands-free, fully automated way. The AWS database blog Migrating a Neo4j graph database to Amazon Neptune with a fully automated utility has more details

## Why this project is used

This AWS CDK app helps you migrate the simple Neo4j movies graph database to Amazon Neptune in a hands-free, fully automated way.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dockerfile, Shell, JavaScript, Groovy
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/aws-iam, @aws-cdk/aws-neptune, @aws-cdk/aws-s3, @aws-cdk/core, aws-cdk, jest
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bootstrapper/lib/bucket-stack.js, bootstrapper/lib/neo4j-stack.js, bootstrapper/lib/neptune-stack.js, bootstrapper/lib/network-stack.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/fully-automated-neo4j-to-neptune/blob/master/README.md
- README SHA: 0fe145058221f42df5039293ca6cca443e20c6df
- Manifests: bootstrapper/package.json, bootstrapper/docker-files/gremlin-345/Dockerfile, bootstrapper/docker-files/neo4j-400/Dockerfile
- Sampled source files: bootstrapper/lib/bucket-stack.js, bootstrapper/lib/neo4j-stack.js, bootstrapper/lib/neptune-stack.js, bootstrapper/lib/network-stack.js
- Git tree state: captured
- Evidence fingerprint: 6eaffeefd89714184ee733e22a55d355fff04b598b4c6415e85551000d621808

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
