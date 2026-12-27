# aws-samples/amazon-ec2-gitlab-runner

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ec2-gitlab-runner
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:02:36+00:00

## Project purpose

This solution automates Gitlab Runner deployment and administrative tasks on Amazon EC2 through Infrastructure-as-Code (IaC).

## Why this project is used

This repository contains code to deploy and manage Gitlab Runners on Amazon EC2.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-auto-scaling, @aws-sdk/client-cloudwatch, @aws-sdk/client-ec2, @aws-sdk/types, @types/aws-lambda, @types/node, copyfiles, typescript
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: runner-monitor-lambda/src/index.ts, runner-monitor-lambda/src/lib/adjustScaling.ts, runner-monitor-lambda/src/lib/asgInfo.ts, runner-monitor-lambda/src/lib/config.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ec2-gitlab-runner/blob/main/README.md
- README SHA: b025cbe2f9ea459d13fed961ba0bd911357892c1
- Manifests: Dockerfile, runner-monitor-lambda/package.json
- Sampled source files: runner-monitor-lambda/src/index.ts, runner-monitor-lambda/src/lib/adjustScaling.ts, runner-monitor-lambda/src/lib/asgInfo.ts, runner-monitor-lambda/src/lib/config.ts
- Git tree state: captured
- Evidence fingerprint: 78db5211e7e8e2516a47d6fefe9b4ec9fc64b26f7dfd6315dfaaf0ea37e5d950

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
