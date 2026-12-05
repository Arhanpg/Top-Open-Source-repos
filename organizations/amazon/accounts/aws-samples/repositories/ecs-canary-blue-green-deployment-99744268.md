# aws-samples/ecs-canary-blue-green-deployment

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ecs-canary-blue-green-deployment](https://github.com/aws-samples/ecs-canary-blue-green-deployment)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/ecs-canary-blue-green-deployment/blob/master/README.md)
- README blob SHA: 225bfcb893e9b67de734776ff0edcef05c4b66bc
- README bytes captured: 9599
- README truncated at capture limit: False
- Repository ID: 99744268
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Example code for demonstrating a canary "blue-green" deployment strategy for use with EC2 Container Service (ECS).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:20:11+00:00

### Short excerpt (up to 300 words)

> Make sure templates can

### README headings

- **NOTE:** Same reference architecture, but using [AWS Fargate](https://aws.amazon.com/fargate/) is available in [fargate branch](https://github.com/awslabs/ecs-canary-blue-green-deployment/tree/fargate)
- Canary Blue/Green deployments on ECS
- Pre-Requisites
- Get going by following these steps
- 1. Create a new S3 bucket from which to deploy our source code (ensure that the bucket is created in the same AWS Region as your network and services will be deployed - which should be _us-east-1_):
- 2. Clone this repo
- 2a (Optional) . Switch to [fargate branch](https://github.com/awslabs/ecs-canary-blue-green-deployment/tree/fargate) , if you want to use [AWS Fargate](https://aws.amazon.com/fargate/)
- 3. Copy all templates and scripts into your bucket
- 4. Create the CloudFormation stack for base setup
- 5. Create the CloudFormation stack for green service deployment
- Testing
- Cleaning Up
- To Do or known issues
- Resources created in this exercise
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: To Do or known issues

> Make sure templates can

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 7,335 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 167
- Forks at capture: 49
- Last updated: 2026-09-08T00:13:25Z
- Last pushed: 2018-10-18T19:45:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ecs-canary-blue-green-deployment)
- [README](https://github.com/aws-samples/ecs-canary-blue-green-deployment/blob/master/README.md)
- [Issues](https://github.com/aws-samples/ecs-canary-blue-green-deployment/issues)
- [Releases](https://github.com/aws-samples/ecs-canary-blue-green-deployment/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
