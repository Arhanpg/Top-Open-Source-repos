# aws-samples/aws-batch-with-ffmpeg

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-batch-with-ffmpeg](https://github.com/aws-samples/aws-batch-with-ffmpeg)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-batch-with-ffmpeg/blob/main/README.md)
- README blob SHA: e3e57d567fb00b3a9fbeaf7f20ef02c190387744
- README bytes captured: 21868
- README truncated at capture limit: False
- Repository ID: 546042402
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deploy a managed FFMPEG with AWS Batch

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T12:57:29+00:00

### Short excerpt (up to 300 words)

> AWS Batch is a The architecture includes 7 You need the following

### README headings

- Create a managed FFmpeg workflow for your media jobs using AWS Batch
- Table of Contents
- Introduction
- Disclaimer And Data Privacy Notice
- Architecture
- Architecture Decision Records
- Diagram
- Install
- Prerequisites
- Deploy the solution with AWS CDK
- Troubleshooting the deployment
- Use the solution
- Who can submit jobs
- Multiple input files
- Cloudformation output of the Amazon S3 bucket created by the solution: s3://batch-FFmpeg-stack-bucketxxxx/
- Amazon S3 key of the input media asset: test/myvideo.mp4
- Amazon S3 key for the output: test/output.mp4
- EC2 instance family: `intel`, `arm`, `amd`, `nvidia`, `fargate`, `fargate-arm`
- Submit job using AWS SDK
- AWS Signature Version 4 Signing process
- Use the solution at scale with AWS Step Functions
- Use the solution with an Amazon S3 Files shared file system
- Extend the solution
- Performance and quality metrics
- Cost
- Development
- Clean up

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> AWS Batch is a

### Architecture and design: Architecture

> The architecture includes 7

### Technology and requirements: Prerequisites

> You need the following

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Dockerfile | 166,034 |
| Python | 153,537 |
| Shell | 14,483 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-servicecatalogappregistry-alpha, aws-cdk.aws_glue_alpha, boto3, cdk-nag, cdklabs.cdk-ssm-documents, from-root, pyyaml
- src/requirements.txt (capture: captured) — dependency clues: aws-requests-auth, aws-xray-sdk, boto3, click, ec2-metadata, ffmpeg_quality_metrics, requests
- src/lambda_functions/metrics/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3
- src/docker-images/5.1/nvidia2004-amd64/Dockerfile (capture: captured)
- src/docker-images/5.1/ubuntu2004-amd64/Dockerfile (capture: captured)
- src/docker-images/5.1/ubuntu2004-arm64/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 66
- Forks at capture: 12
- Last updated: 2026-11-04T09:18:25Z
- Last pushed: 2026-11-04T09:18:35Z
- Topics: aws, batch, ffmpeg, media, transcoding, video, video-processing

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-batch-with-ffmpeg)
- [README](https://github.com/aws-samples/aws-batch-with-ffmpeg/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-batch-with-ffmpeg/issues)
- [Releases](https://github.com/aws-samples/aws-batch-with-ffmpeg/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
