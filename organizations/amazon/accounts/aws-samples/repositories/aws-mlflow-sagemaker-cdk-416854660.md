# aws-samples/aws-mlflow-sagemaker-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-mlflow-sagemaker-cdk](https://github.com/aws-samples/aws-mlflow-sagemaker-cdk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-mlflow-sagemaker-cdk/blob/main/README.md)
- README blob SHA: d00980803619ae8076013b102c66eb6c31bed6e4
- README bytes captured: 37541
- README truncated at capture limit: False
- Repository ID: 416854660
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

MLflow on AWS Fargate integrated with Amazon SageMaker. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T22:06:19+00:00

### Short excerpt (up to 300 words)

> MLflow is an open-source The AWS Cloud Development In this project, we In order to implement

### README headings

- MLflow (Open Machine Learning Platform) on AWS
- Introduction
- Architecture
- MLflow Server
- Amazon HTTP API Gateway
- SageMaker Studio
- Implementation
- Prerequisites
- Architecture
- Create and configure AWS Cloud9 environment
- Provisioning AWS resources using the AWS CDK
- Clone the GitHub repository
- Setting the region
- Resizing the Cloud9
- Install and bootstrap AWS CDK
- Ensure Python 3.8 (or greater) is installed
- Push the `mlflow-pyfunc` container to ECR
- install the libraries
- build and push the container to ECR into your account
- Provisioning AWS resources using the AWS CDK
- Detailed walkthrough the solution
- **MLflowVpcStack**
- Remove default Nginx config
- Copy the modified Nginx conf
- **HttpApiStack**
- *Integration with SageMaker*
- **SageMakerStudioUserStack**
- Provision a new SageMaker Studio domain
- Update an existing SageMaker Studio Domain
- Push the `mlflow-pyfunc` container to ECR

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> MLflow is an open-source

### Getting started and usage: Install and bootstrap AWS CDK

> The AWS Cloud Development

### Architecture and design: Architecture

> In this project, we

### Technology and requirements: Prerequisites

> In order to implement

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 46,026 |
| TypeScript | 16,523 |
| Python | 7,139 |
| Shell | 3,803 |
| JavaScript | 973 |
| Dockerfile | 723 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/nginxAuthentication/package.json (capture: captured) — dependency clues: @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @types/node, aws-cdk, aws-cdk-lib, source-map-support, typescript
- src/mlflow/Dockerfile (capture: captured)
- lab/nginxBasicAuth/source_dir/requirements.txt (capture: captured) — dependency clues: matplotlib, mlflow, sagemaker-experiments
- lab/nginxBasicAuth/source_dir/setup.py (capture: captured)
- src/nginx/basic_auth/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 27
- Forks at capture: 7
- Last updated: 2024-08-12T20:41:59Z
- Last pushed: 2024-07-08T07:37:06Z
- Topics: aws, cdk, fargate, mlflow, mlflow-tracking, nginx, sagemaker

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-mlflow-sagemaker-cdk)
- [README](https://github.com/aws-samples/aws-mlflow-sagemaker-cdk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-mlflow-sagemaker-cdk/issues)
- [Releases](https://github.com/aws-samples/aws-mlflow-sagemaker-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
