# aws-samples/achievement-microservices

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/achievement-microservices
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:09:14+00:00

## Project purpose

This CDK project is a sample solution for achievement microservices in games.\ The sample solution contains AWS Lambda Functions, Amazon DynamoDB Tables, Amazon SQS Queues and Amazon API Gateway.

## Why this project is used

This CDK project is a sample solution for achievement microservices in games.\ The sample solution contains AWS Lambda Functions, Amazon DynamoDB Tables, Amazon SQS Queues and Amazon API Gateway.

## Core features

- the solution is constructed with only serverless services: the solution is constructed with only serverless services
  - Evidence: README.md#Key features
- the solution handles achievement progress additions asynchronously: the solution handles achievement progress additions asynchronously
  - Evidence: README.md#Key features
- a single progress can trigger multiple achievements: a single progress can trigger multiple achievements
  - Evidence: README.md#Key features
- for example, progress with winning matches could trigger achievements for 10 wins, 50 wins and 100 wins.: for example, progress with winning matches could trigger achievements for 10 wins, 50 wins and 100 wins.
  - Evidence: README.md#Key features
- achievement requirements can be appended, and new achievements will be unlocked on the next progress event, as long as the new requirements are after the previo: achievement requirements can be appended, and new achievements will be unlocked on the next progress event, as long as the new requirements are after the previous requirements,
  - Evidence: README.md#Key features
- for example, if there are 10 wins and 50 wins achievements, then you can add 100 wins but not 30 wins.: for example, if there are 10 wins and 50 wins achievements, then you can add 100 wins but not 30 wins.
  - Evidence: README.md#Key features
- the solution has an SQS queue in front, so multiple backend services can send progress events: the solution has an SQS queue in front, so multiple backend services can send progress events
  - Evidence: README.md#Key features
- the solution has an SQS queue for outputting achieved events, you can add handlers to send achieved events back to clients: the solution has an SQS queue for outputting achieved events, you can add handlers to send achieved events back to clients
  - Evidence: README.md#Key features
- for example, have an API server with websocket connection and poll events from the queue: for example, have an API server with websocket connection and poll events from the queue
  - Evidence: README.md#Key features
- the solution is decoupled from game specific details (achievement descriptions, images, titles, and more), the solution simply handles progresses and achievemen: the solution is decoupled from game specific details (achievement descriptions, images, titles, and more), the solution simply handles progresses and achievements with IDs
  - Evidence: README.md#Key features
- the solution handles duplicated messages gracefully using DynamoDB conditional Put: the solution handles duplicated messages gracefully using DynamoDB conditional Put
  - Evidence: README.md#Key features

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/aws-lambda, @types/jest, @types/node, aigle, aws-cdk, aws-cdk-lib, aws-sdk, constructs, jest, prettier, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/achievementMicroservices.ts, bin/achievement-microservices.ts, jest.config.js, lambda/adminHandler.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/achievement-microservices/blob/main/README.md
- README SHA: 7b6fdfad2e40d947c3315c1411583487a4669a7a
- Manifests: package.json
- Sampled source files: lib/achievementMicroservices.ts, bin/achievement-microservices.ts, jest.config.js, lambda/adminHandler.ts
- Git tree state: captured
- Evidence fingerprint: 177690973b8e5ab2ef4b535b192257f99473821e4420b3aae736e451e10fa6d5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
