# aws-samples/aws-autonomous-driving-data-lake-mwaa-ros-bag-image-extraction-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-autonomous-driving-data-lake-mwaa-ros-bag-image-extraction-pipeline](https://github.com/aws-samples/aws-autonomous-driving-data-lake-mwaa-ros-bag-image-extraction-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-autonomous-driving-data-lake-mwaa-ros-bag-image-extraction-pipeline/blob/main/README.md)
- README blob SHA: 8f237a4b8cf7cf976f85f6ebc15065cb7cfc659a
- README bytes captured: 10891
- README truncated at capture limit: False
- Repository ID: 381347205
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS Sample for processing ROS bag files to detect objects within exported images. The solution draws bounding boxes for the detected objects within the exported images.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T12:31:05+00:00

### Short excerpt (up to 300 words)

> This solution describes a workflow that processes ROS bag files on Amazon S3 (https://aws.amazon.com/s3/), extracts individual PNGs from a video stream using AWS Fargate (https://aws.amazon.com/fargate)

### README headings

- Introduction
- Rosbag image processing using Amazon Managed Workflows for Apache Airflow (MWAA)
- Recording reuse
- Support
- Prerequisities
- Architecture
- Deployment
- Testing and inspecting results
- Clean Up
- **Conclusion**
- Deployment Video (optional)
- Deploymeny FAQ (optional)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Rosbag image processing using Amazon Managed Workflows for Apache Airflow (MWAA)

> This solution describes a workflow that processes ROS bag files on Amazon S3 (https://aws.amazon.com/s3/), extracts individual PNGs from a video stream using AWS Fargate (https://aws.amazon.com/fargate)

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 99,203 |
| Shell | 1,997 |
| Dockerfile | 1,172 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws_cdk.aws_dynamodb, aws_cdk.aws_ec2, aws_cdk.aws_ecr, aws_cdk.aws_ecs, aws_cdk.aws_ecs_patterns, aws_cdk.aws_logs, aws_cdk.aws_mwaa, aws_cdk.aws_s3, aws_cdk.aws_s3_deployment, aws_cdk.aws_ssm, aws_cdk.core, boto3
- setup.py (capture: captured)
- requirements/requirements.txt (capture: captured) — dependency clues: Pillow, boto3
- service/Dockerfile (capture: captured)
- service/app/requirements.txt (capture: captured) — dependency clues: boto3, numpy, pandas, psutil, pyarrow, pyyaml, snappy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 2
- Last updated: 2026-02-04T21:58:05Z
- Last pushed: 2023-11-09T22:48:38Z
- Topics: airflow, autonomous-car, autonomous-driving, autonomous-vehicles, cdk, computer-vision, ecs, ecs-fargate, ecs-task, rekognition, rosbag, s3, systems-manager

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-autonomous-driving-data-lake-mwaa-ros-bag-image-extraction-pipeline)
- [README](https://github.com/aws-samples/aws-autonomous-driving-data-lake-mwaa-ros-bag-image-extraction-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-autonomous-driving-data-lake-mwaa-ros-bag-image-extraction-pipeline/issues)
- [Releases](https://github.com/aws-samples/aws-autonomous-driving-data-lake-mwaa-ros-bag-image-extraction-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
