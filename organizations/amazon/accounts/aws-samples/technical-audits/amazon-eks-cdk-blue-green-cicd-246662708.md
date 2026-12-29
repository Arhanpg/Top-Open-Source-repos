# aws-samples/amazon-eks-cdk-blue-green-cicd

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-cdk-blue-green-cicd
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:43:16+00:00

## Project purpose

In this workshop you'll learn building a CI/CD pipeline (AWS CodePipeline) to develop a web-based application, containerize it, and deploy it on a Amazon EKS cluster. You'll use the blue/green method to deploy application and review the switchover using Application Load Balancer (ALB) Target-groups. You will spawn this infrastructure using AWS Cloud Development Kit (CDK), enabling you to reproduce the environment when needed, in relatively fewer lines of code.

## Why this project is used

Repo to build CI/CD pipeline for Blue/Green deployments on EKS using CDK

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, TypeScript, Dockerfile, HTML, Python, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-codebuild, @aws-cdk/aws-codepipeline, @aws-cdk/aws-codepipeline-actions, @aws-cdk/aws-ec2, @aws-cdk/aws-ecr, @aws-cdk/aws-ecs, @aws-cdk/aws-eks, @aws-cdk/aws-events-targets, @aws-cdk/core, @types/jest, @types/node, Click, Flask, Jinja2, MarkupSafe, Werkzeug, aws-cdk, itsdangerous, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: flask-docker-app/app.py, cdk/lib/cdk-stack.ts, cdk/bin/cdk.ts, dockerAssets.d/entrypoint.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-cdk-blue-green-cicd/blob/master/README.md
- README SHA: 61a076ada295710e306d11cdf13ddd3068337250
- Manifests: cdk/package.json, dockerAssets.d/Dockerfile, flask-docker-app/Dockerfile, flask-docker-app/requirements.txt
- Sampled source files: flask-docker-app/app.py, cdk/lib/cdk-stack.ts, cdk/bin/cdk.ts, dockerAssets.d/entrypoint.sh
- Git tree state: captured
- Evidence fingerprint: c244eedd1dc0f0550d4eb80e4c92b9b7a663df4137708965d7d2a4766cb899d9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
