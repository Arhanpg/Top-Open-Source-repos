# aws-samples/sample-llm-uncertainty-monitoring

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-llm-uncertainty-monitoring](https://github.com/aws-samples/sample-llm-uncertainty-monitoring)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-llm-uncertainty-monitoring/blob/main/README.md)
- README blob SHA: 2b6e37d35ecbe5df8d76208328008813922970ff
- README bytes captured: 43040
- README truncated at capture limit: False
- Repository ID: 1297472981
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Monitor LLM predictive uncertainty in production using conformal prediction on AWS — calibration, real-time CloudWatch monitoring, human-in-the-loop routing, batch evaluation. Built on SageMaker AI, Lambda, DynamoDB, SQS, SNS.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:55:15+00:00

### Short excerpt (up to 300 words)

> Turns a single LLM pip install -r requirements.txt Three runtime phases — **Python 3.10+** (tested with

### README headings

- Monitoring LLM Uncertainty in Financial Services on AWS
- What it does
- Why this matters for regulated industries
- How calibration works
- Architecture
- Components
- Data shapes
- Monitoring: mean prediction set size (label-free signal)
- Human review routing
- Uncertainty explainability (XAI)
- Practical considerations
- Why LLMs over traditional classifiers?
- Cost and latency
- Financial services applications
- Adapt to your use case
- Tested with
- Repository layout
- Status
- Interactive demo
- Infrastructure provisioning
- Prerequisites
- Deployment steps
- 1. Set your variables. Replace 'amzn-s3-demo-<your-suffix>' below with a
- globally-unique bucket name you own. Bucket names starting with
- 'amzn-s3-demo-' are reserved by AWS for documentation examples and
- cannot be created; substitute a name specific to your organization
- or project (e.g., 'myorg-uncertainty-deploy-...').
- 2. Install dependencies
- Optional (for data quality validation in step 7):
- pip install pydeequ pyspark

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> Turns a single LLM

### Getting started and usage: 2. Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture

> Three runtime phases —

### Technology and requirements: Prerequisites

> **Python 3.10+** (tested with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 238,180 |
| PowerShell | 606 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: PyYAML, boto3, datasets, matplotlib, numpy, pandas, sagemaker, scipy, wordcloud

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-09-10T14:45:44Z
- Last pushed: 2026-10-13T05:27:58Z
- Topics: aws-samples, cloudwatch, conformal-prediction, financial-services, human-in-the-loop, label-free-monitoring, llm, llm-monitoring, machine-learning, mmlu, predictive-uncertainty, sagemaker, uncertainty-quantification

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-llm-uncertainty-monitoring)
- [README](https://github.com/aws-samples/sample-llm-uncertainty-monitoring/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-llm-uncertainty-monitoring/issues)
- [Releases](https://github.com/aws-samples/sample-llm-uncertainty-monitoring/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
