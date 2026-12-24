# aws-samples/amazon-cloudwatch-agent-to-archive-logs

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudwatch-agent-to-archive-logs
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:39:29+00:00

## Project purpose

This demonstration has the purpose to present how we can use Amazon CloudWatch Agent to collect logs from an Apache Web Server and save it in a S3 Bucket using Amazon CloudWatch Logs Subscription with Kinesis Firehose Delivery Stream. Also we have created a lifecycle configuration rule for the S3 bucket to transition objects to Glacier in order to optimize some storage costs.

## Why this project is used

This demonstration has the purpose to present how we can use Amazon CloudWatch Agent to collect logs from an Apache Web Server and save it in a S3 Bucket using Amazon CloudWatch Logs Subscription with Kinesis Firehose Delivery Stream. Also we have created a lifecycle configuration rule for the S3 bucket to transition objects to Glacier in order to optimize some storage costs.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: templates/userData.sh

## Setup and usage

- Getting Started: The following command will create all needed stack for this demonstration. So you don't need to create anything manually.
- Getting Started: aws cloudformation create-stack \
- Getting Started: --stack-name amazon-cloudwatch-agent-log-archiving \
- Getting Started: --template-body file://templates/template.yaml \
- Getting Started: --parameters ParameterKey=SSHKey,ParameterValue= \
- Getting Started: ParameterKey=BucketName,ParameterValue= \
- Getting Started: --capabilities CAPABILITY_NAMED_IAM
- Getting Started: **Values to be replaced:**

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudwatch-agent-to-archive-logs/blob/main/README.md
- README SHA: a490205e18c926d4693272823bf628bc0cfbc749
- Manifests: none
- Sampled source files: templates/userData.sh
- Git tree state: captured
- Evidence fingerprint: 95385267aed95648fd6344bf6b4b9ec220d8ddec219eb2f07de6a0dd402402c3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
