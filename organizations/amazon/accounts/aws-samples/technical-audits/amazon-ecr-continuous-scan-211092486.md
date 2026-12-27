# aws-samples/amazon-ecr-continuous-scan

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ecr-continuous-scan
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T23:04:05+00:00

## Project purpose

This repo shows how to use the ECR image scanning feature for a scheduled re-scan, that is, scanning images on a regular basis. We will walk you through the setup and usage of this demo.

## Why this project is used

Example container image re-scan with Amazon ECR

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/feature/s3/manager, github.com/aws/aws-sdk-go-v2/service/s3, github.com/gorilla/feeds, github.com/kr/pretty, github.com/satori/go.uuid
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: configs/main.go, findings/main.go, start-scan/main.go, summary/main.go

## Setup and usage

- Installation: In order to build and deploy the service, clone this repo and make sure you've got the following available, locally:
- Installation: Additionally, having jq installed it recommended.
- Installation: Preparing the S3 buckets (make sure that you pick different names for the ECR_SCAN_* buckets):
- Installation: export ECR_SCAN_SVC_BUCKET=ecr-continuous-scan-svc
- Installation: export ECR_SCAN_CONFIG_BUCKET=ecr-continuous-scan-config
- Installation: aws s3api create-bucket \
- Installation: --bucket $ECR_SCAN_SVC_BUCKET \
- Installation: --create-bucket-configuration LocationConstraint=$(aws configure get region) \

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ecr-continuous-scan/blob/master/README.md
- README SHA: 5fb5c927cddb45f7292ca6efe78753919f06ecc4
- Manifests: go.mod, Makefile
- Sampled source files: configs/main.go, findings/main.go, start-scan/main.go, summary/main.go
- Git tree state: captured
- Evidence fingerprint: 8657078a27f1c9ae50886d90909ac3e0468f290d4e8af0b2e9a84bc8e0e4761a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
