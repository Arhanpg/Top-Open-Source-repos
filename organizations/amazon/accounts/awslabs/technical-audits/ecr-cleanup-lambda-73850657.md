# awslabs/ecr-cleanup-lambda

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/ecr-cleanup-lambda
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:49:20+00:00

## Project purpose

The Python script and Lambda function described here help clean up images in Amazon ECR. The script looks for images that are not used in running Amazon ECS tasks that can be deleted. You can configure the script to print the image list first to confirm deletions, specify a region, or specify a number of images to keep for potential rollbacks.

## Why this project is used

A script to discover stale ECR images and take action on them with Lambda to help reduce costs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/ecr-cleanup-lambda/blob/master/README.md
- README SHA: 9d224786a37c86df71ce856d1dd9d5fe566dcfc9
- Manifests: requirements.txt
- Sampled source files: main.py
- Git tree state: captured
- Evidence fingerprint: 037fdbaeebc4c443fcf039b9ed845b9bbf9c208adcdfee9377fcf3a91997e7b4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
