# aws-samples/sample-serverless-llama-server

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-llama-server](https://github.com/aws-samples/sample-serverless-llama-server)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-llama-server/blob/main/README.md)
- README blob SHA: ab2cdd8b6f1d54ed0a6e0c75fc30b8b6d3711422
- README bytes captured: 8713
- README truncated at capture limit: False
- Repository ID: 948939173
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless LLM Inference: Deploy DeepSeek R1 & LLaMA Models on AWS Lambda with Ultra-Fast Cold Starts

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:24:24+00:00

### Short excerpt (up to 300 words)

> This project demonstrates how **Serverless LLM Inference**: Run pip install -r requirements.txt The application consists of AWS SAM CLI AWS **Problem**: Lambda SnapStart has

### README headings

- Serverless LLM Inference: Deploy DeepSeek R1 & LLaMA Models on AWS Lambda with Ultra-Fast Cold Starts
- Overview
- Key Features & Benefits
- Architecture & Components
- How It Works: Solving Serverless LLM Challenges
- Eliminating Cold Start Delays with [Lambda SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html)
- Overcoming Model Size Limitations with [s3mem-run](/s3mem-run/)
- The Combined Approach: Fast, Scalable LLM Inference
- Supported Models
- DeepSeek-R1-Distill-Qwen-1.5B (Recommended)
- Other Compatible Models
- Prerequisites
- Step-by-Step Deployment Guide
- 1. Download and Upload Your Model to S3
- Download the DeepSeek-R1-Distill-Qwen-1.5B Model
- Create a models directory if it doesn't exist
- Download the DeepSeek-R1-Distill-Qwen-1.5B-Q4_K_M.gguf model
- Upload the Model to S3
- Create an S3 bucket (if you don't already have one)
- Upload the model to S3
- 2. Build the Application
- 3. Deploy to AWS
- Using Your Serverless LLM
- Client Setup & Configuration
- API Reference & Examples
- Navigate to the client directory
- Install dependencies (preferably in a virtual environment)
- Run the client with your Lambda function URL
- Advanced Configuration
- Custom Model Parameters

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates how

### Features and capabilities: Key Features & Benefits

> **Serverless LLM Inference**: Run

### Getting started and usage: Install dependencies (preferably in a virtual environment)

> pip install -r requirements.txt

### Architecture and design: Architecture & Components

> The application consists of

### Technology and requirements: Prerequisites

> AWS SAM CLI AWS

### Limitations and security: Overcoming Model Size Limitations with [s3mem-run](/s3mem-run/)

> **Problem**: Lambda SnapStart has

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 20,066 |
| Python | 14,424 |
| Shell | 1,829 |
| Dockerfile | 1,531 |
| Makefile | 709 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- client/requirements.txt (capture: captured) — dependency clues: boto3, python-dotenv, requests
- LlamaServer/Dockerfile (capture: captured)
- LlamaServer/Makefile (capture: captured)
- s3mem-run/Cargo.toml (capture: captured) — dependency clues: anyhow, aws-config, aws-sdk-s3, clap, futures, libc, tokio, tracing, tracing-subscriber
- s3mem-run/Dockerfile (capture: captured)
- s3mem-run/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 15
- Forks at capture: 4
- Last updated: 2026-10-24T03:35:23Z
- Last pushed: 2026-02-03T19:20:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-llama-server)
- [README](https://github.com/aws-samples/sample-serverless-llama-server/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-llama-server/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-llama-server/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
