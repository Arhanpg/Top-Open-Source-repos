# aws-samples/amazon-ecr-ingestion-demo

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ecr-ingestion-demo
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-28T03:37:31+00:00

## Project purpose

Before running the CDK stack, you must build the PullerLambda layer zip file as well as enable Enhanced Scanning in ECR. See below for instructions.

## Why this project is used

Before running the CDK stack, you must build the PullerLambda layer zip file as well as enable Enhanced Scanning in ECR. See below for instructions.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-xray-sdk, boto3, botocore, jmespath, ptyprocess, python-dateutil, s3transfer, six, urllib3, wrapt
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.ts, puller-lambda/lambda_function.py, signer-lambda/lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ecr-ingestion-demo/blob/main/README.md
- README SHA: 86243014118d92a0c2842da6e832fa0c7740060b
- Manifests: puller-lambda/requirements.txt, signer-lambda/Dockerfile, signer-lambda/requirements.txt
- Sampled source files: app.ts, puller-lambda/lambda_function.py, signer-lambda/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: db1536bd83d94ccaef5bd1b2a4756b2223c6f71bf05db6cfb249d2762a4df4bd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
