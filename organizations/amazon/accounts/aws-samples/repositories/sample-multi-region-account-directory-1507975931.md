# aws-samples/sample-multi-region-account-directory

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-region-account-directory](https://github.com/aws-samples/sample-multi-region-account-directory)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-region-account-directory/blob/main/README.md)
- README blob SHA: 8ed588621b6e62900952ef2ec6007429cab456e4
- README bytes captured: 29952
- README truncated at capture limit: False
- Repository ID: 1507975931
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample: a global account directory on an Amazon DynamoDB multi-Region strong consistency global table. Keeps an e-mail address unique across three AWS Regions and tells an app which Region an account lives in, behind one Amazon CloudFront entry with AWS WAF. Non-production sample.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T22:53:47+00:00

### Short excerpt (up to 300 words)

> It does: keep an **Uniqueness.** Registration starts with An AWS account in Security of what you

### README headings

- Multi-Region account directory: one home Region per account, globally unique e-mail
- Contents
- What it does and does not do
- How it works
- Prerequisites
- Cost
- Deploy
- Using the directory
- Public lookup (app)
- Internal directory API (backend)
- Registration and deregistration
- Login flow of the app
- Tests
- What a test deployment showed
- What was not tested
- Security notes
- Clean up
- Contributing and licence

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does and does not do

> It does: keep an

### Architecture and design: How it works

> **Uniqueness.** Registration starts with

### Technology and requirements: Prerequisites

> An AWS account in

### Limitations and security: Security notes

> Security of what you

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 106,987 |
| Shell | 8,792 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- tests/requirements.txt (capture: captured) — dependency clues: boto3, botocore, certifi, charset-normalizer, idna, jmespath, python-dateutil, requests, s3transfer, six, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-23T01:54:46Z
- Last pushed: 2026-12-23T01:54:02Z
- Topics: aws, aws-kms, aws-lambda, aws-waf, cloudfront, dynamodb, global-tables, multi-region, sample

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-region-account-directory)
- [README](https://github.com/aws-samples/sample-multi-region-account-directory/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-region-account-directory/issues)
- [Releases](https://github.com/aws-samples/sample-multi-region-account-directory/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
