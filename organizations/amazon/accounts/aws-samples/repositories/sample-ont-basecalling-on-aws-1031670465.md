# aws-samples/sample-ont-basecalling-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ont-basecalling-on-aws](https://github.com/aws-samples/sample-ont-basecalling-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ont-basecalling-on-aws/blob/main/README.md)
- README blob SHA: 9c316901dfe2e6d51a1cf9a85f4d10eedf175643
- README bytes captured: 29464
- README truncated at capture limit: False
- Repository ID: 1031670465
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Cost-effective and scalable Oxford Nanopore Technologies (ONT) basecalling on AWS using Dorado, Nextflow, and AWS Batch with horizontal GPU scaling

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:39:50+00:00

### Short excerpt (up to 300 words)

> _**ONT basecalling pipeline overview.** pip install -r requirements.txt The architecture combines Nextflow **AWS CLI** - configured All compute instances run

### README headings

- Cost-effective and Scalable Oxford Nanopore Technologies Basecalling on AWS
- Architecture
- Pipeline Overview
- Pre-configured Amazon EC2 GPU Instance Types
- Test Data
- Project Structure
- Prerequisites
- Software Requirements
- AWS Credentials
- AWS Permissions
- Quick Start
- 1. Set AWS Account ID & Region
- 2. Deploy Infrastructure & Build Docker containers
- clone the repository
- change into the directory containing the CDK app
- create a virtualenv:
- activate virtualenv.
- update pip
- install the required dependencies.
- Deploy the CDK stack with Dorado 1.3.0
- Optional: Build specific Dorado version(s)
- Optional: Deploy with EC2 Capacity Block support for P5 instances
- Requires pre-purchased Capacity Block reservation ID and Availability Zone
- 3. Load Test Data
- load and pre-process Genome in a Bottle test data set
- 4. Run Basecalling Workflow
- Nextflow Workflow Configuration
- AWS Configuration
- Software Options
- Input/Output Options

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Pipeline Overview

> _**ONT basecalling pipeline overview.**

### Getting started and usage: install the required dependencies.

> pip install -r requirements.txt

### Architecture and design: Architecture

> The architecture combines Nextflow

### Technology and requirements: Software Requirements

> **AWS CLI** - configured

### Limitations and security: Security Considerations

> All compute instances run

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 65,254 |
| Nextflow | 15,911 |
| Dockerfile | 9,087 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-ecr-deployment, cdk_nag, constructs
- cdk/assets/copy_docker_image_lambda/requirements.txt (capture: captured) — dependency clues: urllib3
- docker/dorado/0.9.6/Dockerfile (capture: captured)
- docker/dorado/1.0.2/Dockerfile (capture: captured)
- docker/dorado/1.1.1/Dockerfile (capture: captured)
- docker/dorado/1.2.0/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-04-27T09:48:03Z
- Last pushed: 2026-05-12T10:54:40Z
- Topics: aws, aws-batch, aws-cdk, basecalling, bioinformatics, docker, dorado, genomics, gpu, nanopore, nextflow, ont, oxford-nanopore, pod5, sequencing, spot-instances

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ont-basecalling-on-aws)
- [README](https://github.com/aws-samples/sample-ont-basecalling-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ont-basecalling-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-ont-basecalling-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
