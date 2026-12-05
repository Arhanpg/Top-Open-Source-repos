# aws-samples/greengrass-v2-spot-robot-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/greengrass-v2-spot-robot-demo](https://github.com/aws-samples/greengrass-v2-spot-robot-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/greengrass-v2-spot-robot-demo/blob/main/README.md)
- README blob SHA: c856930b202495a5fe886645aff01e7a05f6215c
- README bytes captured: 7776
- README truncated at capture limit: False
- Repository ID: 437962258
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:10:02+00:00

### Short excerpt (up to 300 words)

> Copyright 2021 Amazon.com, Inc. See CONTRIBUTING for more

### README headings

- greengrass-v2-spot-robot-demo
- What is it?
- High-level Architecture
- Assumptions
- Setup on Spot CORE / Spot CORE AI
- AWS CLI setup
- AWS CDK v1 setup
- Deploy supporting resources for Spot with CDK
- Setup virtual env
- Download and export ML model
- Define Spot variables
- Deploy CDK app
- Deploy to Spot
- Save password with ssh-copy-id
- Build image, create ECR repository (if necessary), and publish to ECR
- Build for CPU target
- ... or build for Spot CORE AI
- Start your Greengrass core device
- Provision/start Greengrass on target device
- Create secrets
- Update Token Exchange Service (TES) role
- Configure and update deployment
- Running custom Greengrass v2 components on Spot
- Creating a new action
- Executing the action
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Copyright 2021 Amazon.com, Inc.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 92,415 |
| Shell | 8,212 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- spot_demo_cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk.aws-cloudformation, aws-cdk.aws-s3-assets, aws-cdk.aws_codebuild, aws-cdk.aws_codepipeline, aws-cdk.aws_codepipeline_actions, aws_cdk.aws_codecommit, aws_solutions_constructs.aws_iot_lambda, boto3, gluoncv, mxnet
- spot_demo_cdk/setup.py (capture: captured)
- spot_demo_cdk/lambda_py3_bootstrap_edge_manager/requirements.txt (capture: captured) — dependency clues: boto3, crhelper, requests
- spot_demo_cdk/lambda_py3_register_edge_device/requirements.txt (capture: captured) — dependency clues: boto3
- components/aws.samples.spotDemo.PublishRobotState/artifacts/requirements.txt (capture: captured) — dependency clues: awsiotsdk
- components/aws.samples.spotDemo.SageMakerComputeBridge/artifacts/requirements.txt (capture: captured) — dependency clues: awsiotsdk

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-02-04T22:55:05Z
- Last pushed: 2024-05-20T23:22:36Z
- Topics: cdk, codebuild, codecommit, ecr, greengrassv2, lambda, secrets-manager

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/greengrass-v2-spot-robot-demo)
- [README](https://github.com/aws-samples/greengrass-v2-spot-robot-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/greengrass-v2-spot-robot-demo/issues)
- [Releases](https://github.com/aws-samples/greengrass-v2-spot-robot-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
