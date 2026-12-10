# aws-samples/sample-sns-email-notification-china-region

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sns-email-notification-china-region](https://github.com/aws-samples/sample-sns-email-notification-china-region)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sns-email-notification-china-region/blob/main/README.md)
- README blob SHA: 046c4b20708370b184e30e220f4f5153aa6a23f6
- README bytes captured: 20253
- README truncated at capture limit: False
- Repository ID: 1435218190
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Migrate SNS email notifications to a central SQS and Lambda mailer with versioned recipient configuration and authenticated enterprise SMTP, including AWS China examples.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:48:24+00:00

### Short excerpt (up to 300 words)

> After deployment, you manage (Diagram source: docs/architecture.mmd.) Member-account Python 3.10+ (the tools See CONTRIBUTING for reporting

### README headings

- Amazon SNS email notifications through enterprise SMTP
- Architecture
- Prerequisites
- AWS Services Used
- Deployment
- 1. member account(s): CreateDemoTopics=true only for a trial
- 2. central account
- FunctionTimeoutSeconds >= 30 (the mailer keeps 12 s back before each recipient);
- QueueVisibilityTimeoutSeconds >= 6 x FunctionTimeoutSeconds
- 3. SMTP credentials: put {"username": ..., "password": ...} into the <prefix>/smtp secret (the stack generates
- a password for the test server), and the CA's PEM into <prefix>/smtp-ca if it is not publicly trusted.
- Optional test SMTP in the central VPC (then update the central stack with SmtpHost = its output):
- Usage
- Delivery behavior
- Recipient configuration as code
- Migration runbook
- review, commit, then: python3 tools/mailcfg.py $A apply mail-config.yaml --table $CFG --from-git --execute
- publish mode: live with mailcfg.py, then after the first messages:
- Limits
- Cost
- Cleanup
- Security
- Disclaimer
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> After deployment, you manage

### Architecture and design: Architecture

> (Diagram source: docs/architecture.mmd.) Member-account

### Technology and requirements: Prerequisites

> Python 3.10+ (the tools

### Limitations and security: Security

> See CONTRIBUTING for reporting

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 132,565 |
| Shell | 827 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, botocore, jmespath, python-dateutil, s3transfer, six, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-10-31T01:39:16Z
- Last pushed: 2026-10-27T03:56:05Z
- Topics: amazon-sns, amazon-sqs, aws-china, aws-lambda, smtp

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sns-email-notification-china-region)
- [README](https://github.com/aws-samples/sample-sns-email-notification-china-region/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sns-email-notification-china-region/issues)
- [Releases](https://github.com/aws-samples/sample-sns-email-notification-china-region/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
