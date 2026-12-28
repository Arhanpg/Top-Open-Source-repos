# aws-samples/amazon-ecr-replication-for-pub-container-images

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ecr-replication-for-pub-container-images
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-28T10:10:21+00:00

## Project purpose

In the container community, most public container images are located in Docker Hub, Quay, and GCR. In order to get fast, stable, and secure access to these public images from Amazon ECS or EKS, it's recommended to replicate these images to Amazon ECR. There are 2 use cases to have replicated public container images in your private ECR container registry: 1. Replicate frequently used container images into ECR to get fast and stable access in conatiner platform. 2. Due to security and compliance consideration, you may need to have your ECS/EKS cluster in subnet without Internet access and use VPC PrivateLink to get access to ECR.

## Why this project is used

Amazon ECR replication for public container images

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lib/pub-images-mirror-stack.ts, bin/pub-images-mirror.ts, buildspec/mirror-images.sh, jest.config.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ecr-replication-for-pub-container-images/blob/master/README.md
- README SHA: f8985f744937f7115581017aee0501309fb8ba0a
- Manifests: package.json
- Sampled source files: lib/pub-images-mirror-stack.ts, bin/pub-images-mirror.ts, buildspec/mirror-images.sh, jest.config.js
- Git tree state: captured
- Evidence fingerprint: 50b9b11ac00ebe7f71d2fd3147dbe827431df1af125436a50e9bf74f5e8ada70

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
