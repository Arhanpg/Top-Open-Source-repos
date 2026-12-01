# aws-samples/aws-iam-access-analyzer-kms-blog

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-iam-access-analyzer-kms-blog](https://github.com/aws-samples/aws-iam-access-analyzer-kms-blog)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-iam-access-analyzer-kms-blog/blob/master/README.md)
- README blob SHA: 6c7f5e7b8f47ab48c6e28a5df1cff571e36d3705
- README bytes captured: 10281
- README truncated at capture limit: False
- Repository ID: 331687830
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

How to use AWS IAM Access Analyzer API to detect public access to AWS resources on example of AWS KMS CMK

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T16:59:15+00:00

### Short excerpt (up to 300 words)

> 1. Resources supported by

### README headings

- Using AWS IAM Access Analyzer API to detect public access to AWS KMS CMK
- Solution overview
- Repository structure
- Deployment
- Serverless Application Model (SAM) deployment
- Manual deployment
- Clone the source code repository to your local enviroment
- Create SNS topic and subscription
- Add permissions to enable EventBridge to publish to SNS topic
- Create Lambda execution role
- Create Lambda function
- Create an EventBridge rule and wire it to the Lambda function
- Create an EventBridge rule to publish findings to Amazon SNS topic
- Test detection of public access for AWS KMS key polices

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution overview

> 1. Resources supported by

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 9,239 |
| Makefile | 1,073 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- Pipfile (capture: captured) — dependency clues: name, python_version, url, verify_ssl
- functions/requirements.txt (capture: captured)
- functions/access-analyzer-kms/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 5
- Last updated: 2026-04-10T17:11:35Z
- Last pushed: 2021-07-16T08:32:31Z
- Topics: accessanalyzer, aws, cmk, kms

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-iam-access-analyzer-kms-blog)
- [README](https://github.com/aws-samples/aws-iam-access-analyzer-kms-blog/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-iam-access-analyzer-kms-blog/issues)
- [Releases](https://github.com/aws-samples/aws-iam-access-analyzer-kms-blog/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
