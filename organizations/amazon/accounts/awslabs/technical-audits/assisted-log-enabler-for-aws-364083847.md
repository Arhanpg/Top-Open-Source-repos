# awslabs/assisted-log-enabler-for-aws

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/assisted-log-enabler-for-aws
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:50:28+00:00

## Project purpose

Assisted Log Enabler for AWS is for customers who do not have logging turned on for various services, and lack knowledge of best practices and/or how to turn them on.

## Why this project is used

Assisted Log Enabler for AWS  - Find AWS resources that are not logging, and turn them on.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: assisted_log_enabler.py, subfunctions/ALE_cleanup_single.py, subfunctions/ALE_dryrun_multi.py, subfunctions/ALE_dryrun_single.py

## Setup and usage

No setup information established.

## Limitations and caveats

- GovCloud Compatibility: To run Assisted Log Enabler for AWS on GovCloud, make the following adjustments to the code:
- GovCloud Compatibility: 1. Replace region_list in with only GovCloud regions (i.e. region_list = ['us-gov-east-1', 'us-gov-west-1']) in all files in the subfunctions directory.
- GovCloud Compatibility: 2. Replace all ARNs to use the GovCloud ARN format (Switch arn:aws to arn:aws-us-gov)
- GovCloud Compatibility: 3. Set LocationConstraint in bucket creation for WAFv2 logging function (wafv2_logs) to a GovCloud region, for example:
- GovCloud Compatibility: CreateBucketConfiguration={
- GovCloud Compatibility: "LocationConstraint": "us-gov-east-1"
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/assisted-log-enabler-for-aws/blob/main/README.md
- README SHA: 43a920fd21c7c0d420d1315a8b61a28798e885e8
- Manifests: pyproject.toml
- Sampled source files: assisted_log_enabler.py, subfunctions/ALE_cleanup_single.py, subfunctions/ALE_dryrun_multi.py, subfunctions/ALE_dryrun_single.py
- Git tree state: captured
- Evidence fingerprint: 12538320dc514c7ffa1daba708cc6512307a80e55c23086037cdf1a46e8bb22e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
