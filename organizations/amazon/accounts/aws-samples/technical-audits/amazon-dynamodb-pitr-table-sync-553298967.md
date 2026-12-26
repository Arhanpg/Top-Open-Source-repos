# aws-samples/amazon-dynamodb-pitr-table-sync

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-dynamodb-pitr-table-sync
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:15:47+00:00

## Project purpose

This serverless application deploys an AWS lambda function that reacts on a PointInTimeRecovery Amazon DynamoDB event and clones the settings on the target Amazon DynamoDB table such that source and target table have the same settings.

## Why this project is used

This serverless application deploys an AWS lambda function that reacts on a PointInTimeRecovery Amazon DynamoDB event and clones the settings on the target Amazon DynamoDB table such that source and target table have the same settings.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-lambda-powertools, aws-xray-sdk, boto3, mock, pydantic, pytest, pytest-mock
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/table_sync/app.py, src/__init__.py, src/model/__init__.py, src/model/aws/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: Please update Pydantic, boto3, aws-lambda-powertools as and when updates are available.
- Security: Alternatively, you can use pip-audit to detect any vulnerabilities.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-dynamodb-pitr-table-sync/blob/main/README.md
- README SHA: ed1f7437bc637bfaf8f771c1edee4e1e0dcbb9cd
- Manifests: src/requirements.txt, tests/requirements.txt
- Sampled source files: src/table_sync/app.py
- Git tree state: captured
- Evidence fingerprint: c8c4ff817dabaa561a13292b036d5cb28ffaafcf99eefcce1f19c66dab077643

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
