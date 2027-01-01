# aws-samples/amazon-guardduty-automated-response-sample

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-guardduty-automated-response-sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:48:08+00:00

## Project purpose

This project, when deployed in an AWS account, will break your application if Amazon GuardDuty detects activity related to running EC2 instances, IAM credentials or S3 buckets. This is by design. Using Amazon GuardDuty, this project will monitor for malicious activity occuring in your account and automatically respond by doing the following:

## Why this project is used

Automated Amazon GuardDuty Security Response

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/quarantine/__init__.py, src/quarantine/constants.py, src/quarantine/lambda_handler.py, src/quarantine/plugins/01_console_screenshot.py

## Setup and usage

- Installation: The CloudFormation stack must be deployed in the same AWS account and region where a GuardDuty detector has been configured and your EC2 instances are running.
- Installation: git clone https://github.com/aws-samples/amazon-guardduty-automated-response-sample
- Installation: cd amazon-guardduty-automated-response-sample
- Installation: --tags "GITHUB_ORG=aws-samples GITHUB_REPO=amazon-guardduty-automated-response-sample"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-guardduty-automated-response-sample/blob/main/README.md
- README SHA: 60ca41b7d71fc066c3d9a2e89a3a625daf30638f
- Manifests: Makefile, pyproject.toml, src/requirements.txt
- Sampled source files: src/quarantine/__init__.py, src/quarantine/constants.py, src/quarantine/lambda_handler.py, src/quarantine/plugins/01_console_screenshot.py
- Git tree state: captured
- Evidence fingerprint: eb18d06182315536f2cb46b47efa49b21cbcb62fd0d89eacad46abbebd93cc7b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
