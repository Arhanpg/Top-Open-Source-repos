# aws-samples/amazon-ebs-snapshot-tier-evaluator

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ebs-snapshot-tier-evaluator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:51:48+00:00

## Project purpose

This sample was written to enable "What If" cost analysis associated with moving an Amazon EBS Snapshot from Amazon EBS Standard Tier to Amazon EBS Archive Tier storage. The main output of this solution is the estimated AWS cost assosciated with the target snapshot in both Standard and Archive tiers.

## Why this project is used

Evaluation sample solution to help "What If" Cost Analysis for moving an Amazon EBS Snapshot from Amazon EBS Standard Tier to Amazon EBS Archive Tier storage.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, boto3, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: index.ts, src/consolidate_to_s3.py, src/get_snapshot_list.py, src/processing_status_checker.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ebs-snapshot-tier-evaluator/blob/main/README.md
- README SHA: 950d23b30fec9f2edc3531d353259af3bf4794f8
- Manifests: package.json, requirements.txt
- Sampled source files: index.ts, src/consolidate_to_s3.py, src/get_snapshot_list.py, src/processing_status_checker.py
- Git tree state: captured
- Evidence fingerprint: 5d9cd9626b294583511f63ca9f2b8245fbc3751d80a9a00c63195d6993bea80c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
