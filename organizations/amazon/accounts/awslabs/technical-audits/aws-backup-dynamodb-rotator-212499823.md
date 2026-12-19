# awslabs/aws-backup-dynamodb-rotator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-backup-dynamodb-rotator
- Default branch: mainline
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:26:14+00:00

## Project purpose

The AWS Backup DynamoDB Rotator ("the app") restores an [Amazon DynamoDB][dynamodb-home] backup to a new timestamped table, allowing you to test your backups and populate reporting, staging, or development environments.

## Why this project is used

The AWS Backup DynamoDB Rotator restores DynamoDB backups to a new timestamped table based on patterns you specify.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: functions/check-restore-status/main.go, functions/restore-backup/main.go, functions/start-workflow/main.go, functions/update-ssm-parameter/main.go

## Setup and usage

- Getting started: To get the AWS Backup DynamoDB Rotator up and running in your own AWS account, follow these steps (if you do not have an AWS account, please see How do I create and activate a new Amazon Web Services account?):
- Getting started: 1. Go to the [AWS Backup DynamoDB Rotator][aws-backup-dynamodb-rotator] page in the AWS Console. *Note: If you are logged in as an IAM user, ensure your account has permissions to create and manage the necessary resources and components for this application.*
- Getting started: 1. Under the *Application Settings* section, enter values for each of the parameters as described above.
- Getting started: 1. Ensure that the checkbox next to *I acknowledge that this app creates custom IAM roles and resource policies.* is selected.
- Getting started: 1. In the bottom right, choose *Deploy*. SAR deploys the app into your AWS account.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-backup-dynamodb-rotator/blob/mainline/README.md
- README SHA: 207b61ec404017cbb2f435ed16aaf432d6fbea94
- Manifests: go.mod, Makefile
- Sampled source files: functions/check-restore-status/main.go, functions/restore-backup/main.go, functions/start-workflow/main.go, functions/update-ssm-parameter/main.go
- Git tree state: captured
- Evidence fingerprint: f753717bab09a2f00656efc05853258142ae1a4847c0b612683083eef1f56481

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
