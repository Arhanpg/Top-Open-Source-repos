# aws-samples/amazon-cloudfront-pixel-tracking

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudfront-pixel-tracking
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:16:03+00:00

## Project purpose

This solution builds an edge solution using Amazon CloudFront with real-time logs. When a HTTP request is made to serve a 1x1 transparent pixel HTML tag, fields are logged such as c-ip, timestamp, cs-uri-query, etc.. Real-time logs integrates with Kinesis Data Streams which is then delivered to Kinesis Data Firehose to store in S3 for future processing.

## Why this project is used

Sample application for pixel tracking using edge services on AWS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, HTML, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/aws-glue-alpha, @aws-cdk/aws-kinesisfirehose-alpha, @aws-cdk/aws-kinesisfirehose-destinations-alpha, @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/cloudfront-pixel-tracking-stack.ts, bin/amazon-cloudfront-pixel-tracking.ts, jest.config.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudfront-pixel-tracking/blob/main/README.md
- README SHA: 2905406b3dc2a89b161953153a41c9798ccdc61a
- Manifests: package.json
- Sampled source files: lib/cloudfront-pixel-tracking-stack.ts, bin/amazon-cloudfront-pixel-tracking.ts, jest.config.js
- Git tree state: captured
- Evidence fingerprint: 52ec7f1e30ee0aa6f6ba97a2d70de76514a06495fa9e96aadb5422eb85df0bab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
