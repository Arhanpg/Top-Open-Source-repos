# aws-samples/amazon-cloudfront-cache-graphql

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudfront-cache-graphql
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:15:35+00:00

## Project purpose

Amazon CloudFront does not cache GraphQL queries. This is because GraphQL queries are internally HTTP POST requests. However, for non-mutation queries, there are cases where you may want to cache them in edge. In this repository, show you how to cache GraphQL query responses in Amazon CloudFront by converting the HTTP method in Lambda@Edge.

## Why this project is used

Amazon CloudFront does not cache GraphQL queries. This is because GraphQL queries are internally HTTP POST requests. However, for non-mutation queries, there are cases where you may want to cache them in edge. In this repository, show you how to cache GraphQL query responses in Amazon CloudFront by converting the HTTP method in Lambda@Edge.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Ruby, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, Bundler manifest, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/amazon-cloudfront-cache-graphql-stack.ts, bin/amazon-cloudfront-cache-graphql.ts, container/app.rb, jest.config.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudfront-cache-graphql/blob/main/README.md
- README SHA: d9531988d563592d483d33a667c3ef58dddd516e
- Manifests: package.json, container/Dockerfile, container/Gemfile
- Sampled source files: lib/amazon-cloudfront-cache-graphql-stack.ts, bin/amazon-cloudfront-cache-graphql.ts, container/app.rb, jest.config.js
- Git tree state: captured
- Evidence fingerprint: 9d1a4ae9018b3d0b2698a899e1d969e9d71f018937b1fa0931cff3acd164edba

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
