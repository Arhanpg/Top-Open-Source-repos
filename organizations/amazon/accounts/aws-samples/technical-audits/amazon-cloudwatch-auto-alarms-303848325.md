# aws-samples/amazon-cloudwatch-auto-alarms

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudwatch-auto-alarms
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:48:09+00:00

## Project purpose

The CloudWatchAutoAlarms AWS Lambda function enables you to quickly and automatically create a standard set of CloudWatch alarms for your Amazon EC2 instances or AWS Lambda functions using tags. It prevents errors that may occur by manually creating alarms, reduces the time required to deploy alarms, and reduces the skills gap required in order to create and manage alarms. It can be especially useful during a large migration to AWS where many resources may be migrated into your AWS account at once.

## Why this project is used

Automatically create and configure Amazon CloudWatch alarms for EC2 instances, RDS, and AWS Lambda using tags for standard and custom CloudWatch Metrics.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/actions.py, src/cw_auto_alarms.py, userdata_linux_advanced.sh, userdata_linux_basic.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudwatch-auto-alarms/blob/main/README.md
- README SHA: b9d6756721724e5f44456505f081795ed7cbac17
- Manifests: none
- Sampled source files: src/actions.py, src/cw_auto_alarms.py, userdata_linux_advanced.sh, userdata_linux_basic.sh
- Git tree state: captured
- Evidence fingerprint: 47add8d1a79258275e82a42a8144c31deedab40fe4944e4fbce8dfd29722468f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
