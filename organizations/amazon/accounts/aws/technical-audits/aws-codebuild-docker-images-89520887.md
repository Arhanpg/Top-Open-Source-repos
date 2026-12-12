# aws/aws-codebuild-docker-images

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-codebuild-docker-images
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T02:54:28+00:00

## Project purpose

This repository holds Dockerfiles of official AWS CodeBuild curated Docker images. Please refer to the AWS CodeBuild User Guide for list of environments supported by AWS CodeBuild.

## Why this project is used

Official AWS CodeBuild repository for managed Docker images http://docs.aws.amazon.com/codebuild/latest/userguide/build-env-ref.html

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dockerfile, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: al/aarch64/standard/3.0/dockerd-entrypoint.sh, al/aarch64/standard/4.0/dockerd-entrypoint.sh, al/x86_64/standard/5.0/dockerd-entrypoint.sh, al/x86_64/standard/6.0/dockerd-entrypoint.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/aws-codebuild-docker-images/blob/master/README.md
- README SHA: 457df342c57621e2c73c5daf52886d975f5cae5f
- Manifests: Makefile, al-lambda/aarch64/corretto11/Dockerfile, al-lambda/aarch64/corretto17/Dockerfile, al-lambda/aarch64/corretto21/Dockerfile, al-lambda/aarch64/corretto25/Dockerfile, al-lambda/aarch64/dotnet10/Dockerfile
- Sampled source files: al/aarch64/standard/3.0/dockerd-entrypoint.sh, al/aarch64/standard/4.0/dockerd-entrypoint.sh, al/x86_64/standard/5.0/dockerd-entrypoint.sh, al/x86_64/standard/6.0/dockerd-entrypoint.sh
- Git tree state: captured
- Evidence fingerprint: a42225ffd88c7051aec5f22475b257ece966d25aaf3f0ed2d1979995161f3a6d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
