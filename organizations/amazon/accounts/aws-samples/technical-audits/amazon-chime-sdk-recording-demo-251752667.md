# aws-samples/amazon-chime-sdk-recording-demo

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-chime-sdk-recording-demo
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:38:49+00:00

## Project purpose

This repository contains resources for building a demo application that records media from Amazon Chime SDK meeting sessions. Included is a Docker image and serverless AWS CloudFormation templates that you can deploy to your AWS Account. The Walkthrough will show you how to create a container using the Docker image and upload it to Amazon Elastic Container Registry (ECR), which is referenced by a Amazon Elastic Container Service (ECS) task. AWS CloudFormation templates orchestrate resources (including Amazon APIGateway, Amazon Lambda, and Amazon ECS) that run the recording demo application. When deployed, the startRecording API will enable "a bot" (i.e. a headless meeting attendee) to join an Amazon Chime SDK meeting session via a URL and record the meeting's audio, video and screen share in high definition (1080p at 30fps by default, but configurable) and stream output to a specified Am

## Why this project is used

This repository contains resources for building a demo application that records media from Amazon Chime SDK meeting sessions. Included is a Docker image and serverless AWS CloudFormation templates that you can deploy to your AWS Account. The Walkthrough will show you how to create a container using the Docker image and upload it to Amazon Elastic Container Registry (ECR), which is referenced by a Amazon Elastic Container Service (ECS) task. AWS CloudFormation templates orchestrate resources (including Amazon APIGateway, Amazon Lambda, and Amazon ECS) that run the recording demo application. When deployed, the startRecording API will enable "a bot" (i.e. a headless meeting attendee) to join an Amazon Chime SDK meeting session via a URL and record the meeting's audio, video and screen share in high definition (1080p at 30fps by default, but configurable) and stream output to a specified Am

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-sdk
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/index.js, deploy.js, recording/record.js, recording/run.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-chime-sdk-recording-demo/blob/master/README.md
- README SHA: 8fe8c477af3c8d5d19d957d581807efc8f8183bb
- Manifests: Dockerfile, Makefile, recording/package.json
- Sampled source files: src/index.js, deploy.js, recording/record.js, recording/run.sh
- Git tree state: captured
- Evidence fingerprint: e09bffd7d450d1b875ef4b9ae4a1f5de2b4f011b4aab9d2c5a85142e19299bfc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
