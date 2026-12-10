# aws-samples/sample-serverless-batch-orchestration-for-mainframe-modernization

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-batch-orchestration-for-mainframe-modernization](https://github.com/aws-samples/sample-serverless-batch-orchestration-for-mainframe-modernization)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-batch-orchestration-for-mainframe-modernization/blob/main/README.md)
- README blob SHA: 29df61ccefb5baa4d382b07ffa06f9aa3368c67d
- README bytes captured: 11659
- README truncated at capture limit: False
- Repository ID: 1379846691
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deployable reference for replacing a mainframe batch scheduler (e.g. Control-M, CA7) with a serverless orchestration layer on AWS — Step Functions, Lambda, and ECS Fargate, with S3 as the inter-job data layer.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:20:00+00:00

### Short excerpt (up to 300 words)

> This reference replaces the An AWS account you What the sample already

### README headings

- Replacing Mainframe Batch Schedulers with AWS Step Functions and ECS Fargate — IaC Reference Implementation
- Contents
- Architecture
- The sample chain
- What's in here
- Faithful skeleton vs runnable stub (the container)
- Prerequisites
- Deploy (sandbox account)
- 1. foundation + IAM
- 2. build + push the runnable stub image
- 3. package Lambda + ASL to an artifact bucket
- 4. app stacks
- Run a test execution
- seed inputs under an isolated test prefix
- Teardown
- empty + delete the data and artifact buckets, and the ECR repo, separately.
- Notes / caveats
- Security
- Disclaimer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> This reference replaces the

### Technology and requirements: Prerequisites

> An AWS account you

### Limitations and security: Security

> What the sample already

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 9,449 |
| Java | 9,171 |
| Groovy | 4,917 |
| Dockerfile | 2,843 |
| Shell | 1,650 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- container/Dockerfile (capture: captured)
- container/runnable-stub/Dockerfile (capture: captured)
- container/runnable-stub/pom.xml (capture: captured) — dependency clues: batch-stub, bom, maven-shade-plugin, s3
- lambda/file_check/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-09-21T15:04:15Z
- Last pushed: 2026-09-21T14:47:44Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-batch-orchestration-for-mainframe-modernization)
- [README](https://github.com/aws-samples/sample-serverless-batch-orchestration-for-mainframe-modernization/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-batch-orchestration-for-mainframe-modernization/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-batch-orchestration-for-mainframe-modernization/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
