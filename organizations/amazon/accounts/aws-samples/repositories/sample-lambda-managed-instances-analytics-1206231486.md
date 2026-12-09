# aws-samples/sample-lambda-managed-instances-analytics

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lambda-managed-instances-analytics](https://github.com/aws-samples/sample-lambda-managed-instances-analytics)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lambda-managed-instances-analytics/blob/main/README.md)
- README blob SHA: bcf5bc166cb9f47f651764aac015c09fb7bdfb62
- README bytes captured: 22302
- README truncated at capture limit: False
- Repository ID: 1206231486
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project showcases how to use AWS Lambda Managed Instances with AI/ML capabilities for real-time customer analytics

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:37:39+00:00

### Short excerpt (up to 300 words)

> This project showcases how **FastEmbed Integration**: Semantic search python3 -m venv venv AWS CLI configured with **Cognito Authentication**: All API

### README headings

- AI-Powered Customer Analytics with Lambda Managed Instances
- About this Project
- Key Features
- Performance & Optimization Features
- Multi-Concurrency Customer Analysis
- Semantic Search Optimization
- Prerequisites
- Project Structure
- Data Generation
- Generated Data Schema
- Deployment
- Option 1: Automated Deployment (Recommended)
- Step 1: Data Setup (One-time)
- Step 2: Lambda Deployment
- Option 2: Manual Deployment
- Step 1: Generate Data
- Install dependencies
- Generate sample data
- Step 2: Upload to S3
- Create S3 bucket
- Upload data
- Step 3: Build Container Image
- Build (requires Docker or Finch running)
- Step 4: Deploy Lambda
- Deploy with automatic ECR repository creation
- Note: SubnetIds - recommend at least 2 subnets across AZs for resiliency
- SecurityGroupId must be from the same VPC as the subnets
- Step 5: Configure Authentication
- Get stack outputs
- Strip https:// and create config.js

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About this Project

> This project showcases how

### Features and capabilities: Key Features

> **FastEmbed Integration**: Semantic search

### Getting started and usage: Install dependencies

> python3 -m venv venv

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security Features

> **Cognito Authentication**: All API

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 39,401 |
| JavaScript | 38,408 |
| Shell | 13,549 |
| CSS | 13,204 |
| HTML | 3,807 |
| Dockerfile | 1,885 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- customer_analytics/Dockerfile (capture: captured)
- customer_analytics/requirements.txt (capture: captured) — dependency clues: boto3, fastembed, numpy, onnxruntime, pandas, psutil, pyarrow

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-04-21T01:46:01Z
- Last pushed: 2026-04-13T13:50:13Z
- Topics: ai, aiml, all-minilm-l6-v2, analytics, aws, customer-analytics, fastembed, inmemory, lambda, lambda-container, lambda-function, lambda-managed-instances, llm, s3, s3-bucket, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lambda-managed-instances-analytics)
- [README](https://github.com/aws-samples/sample-lambda-managed-instances-analytics/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lambda-managed-instances-analytics/issues)
- [Releases](https://github.com/aws-samples/sample-lambda-managed-instances-analytics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
