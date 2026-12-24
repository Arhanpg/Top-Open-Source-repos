# aws-samples/amazon-cloudwatch-alarm-formatted-email

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-cloudwatch-alarm-formatted-email
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:41:13+00:00

## Project purpose

This solution enables you to customize CloudWatch alarm email alerts using Amazon Simple Email Service (Amazon SES) and AWS Lambda. You will be able to extract the relevant bits of information that you need from the alarm message and display them in an easy-to-read HTML format.

## Why this project is used

Customize the format of Amazon CloudWatch alarms email notifications using Amazon SES and AWS Lambda

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cwalarm-formatted-email-lambda.py

## Setup and usage

- Usage: After the deployment, you should be able to test out the soltuion by creating a CloudWatch Alarm based on EC2 metric and associating it to the SNS topic deployed by the CloudFormation stack.
- Usage: Once the alarm is triggered, you should receive an HTML formatted email notification to the address specified in the pEmailToAddress CloudFormation paramter.
- Usage: **Note**: Although most of the time each message will be delivered to your application exactly once, the distributed nature of Amazon SNS and transient network conditions could result in occasional, duplicate messages at the subscriber end.

## Limitations and caveats

- Security: Amazon SNS provides in-transit encryption by default. It is recommended to also enable server side encryption using AWS KMS Customer managed CMK.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-cloudwatch-alarm-formatted-email/blob/main/README.md
- README SHA: 3eff44f4c631b4ce264e575f0f94e12ec6ffe121
- Manifests: none
- Sampled source files: src/cwalarm-formatted-email-lambda.py
- Git tree state: captured
- Evidence fingerprint: 1a7fef6b5783c4271d8ba3ad03897f132e187c9b7d4ae5ad51f8226a68a2c252

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
