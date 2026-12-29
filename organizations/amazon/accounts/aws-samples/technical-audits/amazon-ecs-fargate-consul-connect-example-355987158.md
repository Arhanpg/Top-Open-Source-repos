# aws-samples/amazon-ecs-fargate-consul-connect-example

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ecs-fargate-consul-connect-example
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T00:19:38+00:00

## Project purpose

In this example we'll configure several Amazon ECS container services running on AWS Fargate to join and communicate via a Consul Connect service mesh with a control plane hosted in Amazon EC2.

## Why this project is used

In this example we'll configure several Amazon ECS container services running on AWS Fargate to join and communicate via a Consul Connect service mesh with a control plane hosted in Amazon EC2.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, JavaScript, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk-containers/ecs-service-extensions, @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/aws-ecs, @aws-cdk/aws-iam, @aws-cdk/aws-secretsmanager, @aws-cdk/core, @aws-quickstart/ecs-consul-mesh-extension, @types/jest, @types/node, aws-cdk, cdk, express, jest, request, request-promise-native, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdk/app/bin/app.ts, services/greeter/src/index.js, services/greeting/src/index.js, services/name/src/index.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ecs-fargate-consul-connect-example/blob/main/README.md
- README SHA: 8df5806c985d944292dba264b699479b76b1a0ca
- Manifests: cdk/app/package.json, services/greeter/client/Dockerfile, services/greeter/src/Dockerfile, services/greeter/src/package.json, services/greeting/client/Dockerfile, services/greeting/src/Dockerfile
- Sampled source files: cdk/app/bin/app.ts, services/greeter/src/index.js, services/greeting/src/index.js, services/name/src/index.js
- Git tree state: captured
- Evidence fingerprint: 148a1d4c22906711954697408be0dbc21c8865686b7cf4b9c7db871e1c947f1d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
