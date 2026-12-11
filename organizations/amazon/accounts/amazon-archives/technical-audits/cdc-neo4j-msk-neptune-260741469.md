# amazon-archives/cdc-neo4j-msk-neptune

- Company: Amazon
- Account: amazon-archives
- Repository: https://github.com/amazon-archives/cdc-neo4j-msk-neptune
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:16:52+00:00

## Project purpose

Node.js and npm and Configure AWS CLI configured in the AWS profile must have the privileges to provision the following resources. Please note, while working with AWS acounts, IAM users and policies always follow IAM best practices: AWS CDK

## Why this project is used

After you migrate from an existing graph database to Amazon Neptune, you might want to capture and process changed data in real time. Continuous replication of databases using the change data capture technique allows you to unlock your data and make it available to other systems for use cases such as distributed data processing, building an enterprise data lake, and modernizing your existing database. In the previous post of this series, we demonstrated with an example solution, how to perform automated migration from Neo4j to Amazon Neptune. If you are looking beyond one-time migration and want to keep both databases in sync you might want to run an ongoing replication using the change data capture technique.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/aws-iam, @aws-cdk/aws-msk, @aws-cdk/aws-neptune, @aws-cdk/aws-s3, @aws-cdk/core, aws-cdk, aws-sdk, gremlin, jest, kafkajs, prompts
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: transformation-app/index.js, bootstrapper/lib/direct/describe-stacks.js, bootstrapper/lib/direct/export-msk-neptune-info.js, bootstrapper/lib/direct/msk-setup.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-archives/cdc-neo4j-msk-neptune/blob/master/README.md
- README SHA: c56e274bbcc45ec11434054ac58c67fa0abcf52f
- Manifests: bootstrapper/package.json, transformation-app/package.json, docker-files/kafka-topic-service/Dockerfile, docker-files/neo4j-service/Dockerfile, docker-files/startup-service/Dockerfile, docker-files/transformation-service/Dockerfile
- Sampled source files: transformation-app/index.js, bootstrapper/lib/direct/describe-stacks.js, bootstrapper/lib/direct/export-msk-neptune-info.js, bootstrapper/lib/direct/msk-setup.js
- Git tree state: captured
- Evidence fingerprint: 568265ae41e75e5ed7c6fd63c3803dbb21fc01b10cc41ff7baca4dfee48dd8d2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
