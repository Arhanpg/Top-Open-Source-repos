# aws-samples/sample-aiops-on-amazon-sagemakerai

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aiops-on-amazon-sagemakerai](https://github.com/aws-samples/sample-aiops-on-amazon-sagemakerai)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aiops-on-amazon-sagemakerai/blob/main/README.md)
- README blob SHA: e321d72f90a29586d1a520b93cda4fb9b2e45441
- README bytes captured: 5755
- README truncated at capture limit: False
- Repository ID: 1050027131
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A collection of examples and resources for operationalizing GenAI and ML workloads on Amazon SageMakerAI with integrated SageMaker-managed MLflow and Amazon Bedrock.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:30:16+00:00

### Short excerpt (up to 300 words)

> The AWS ModelOps covering Example with step-by-step instructions

### README headings

- AWS ModelOps on Amazon SageMakerAI
- Overview
- Repository Structure
- Workshops
- [ModelOps with SageMakerAI Managed MLflow](./workshops/aiops-with-sagemaker-mlflow/)
- Operations
- [SageMaker MLflow Migration](./operations/sagemaker-mlflow-migration/)
- Monitoring
- [Predictive ML Batch Monitoring Pipeline with Evidently AI and MLflow](./monitoring/predictiveml-batch-monitoring-pipeline/)
- [Predictive ML Batch Monitoring Pipeline](./monitoring/predictiveml-batch-monitoring-pipeline/)
- [Predictive ML Endpoint Monitoring](./monitoring/predictiveml-endpoint-monitoring/)
- [Automated Drift and Trend Monitoring](./monitoring/sagemaker-automated-drift-and-trend-monitoring/)
- [LLM Inference Monitoring](./monitoring/sagemaker-endpoint-llm-monitoring/)
- [SageMaker Resource Observability with Grafana](./monitoring/resource-monitoring-grafana/)
- [LLM Quality Observability with Grafana](./monitoring/quality-monitoring-with-grafana/)
- Examples
- [SageMaker Managed MLflow Observability for Strands Agents on Amazon Bedrock AgentCore](./examples/sagemaker-mlflow-agentcore-runtime/)
- Getting Started
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The AWS ModelOps covering

### Getting started and usage: [SageMaker Managed MLflow Observability for Strands Agents on Amazon Bedrock AgentCore](./examples/sagemaker-mlflow-agentcore-runtime/)

> Example with step-by-step instructions

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 624,592 |
| Python | 94,566 |
| TypeScript | 12,591 |
| Shell | 7,125 |
| Dockerfile | 923 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- evaluation/sagemaker-mlflow-evaluation-driven-development/requirements.txt (capture: captured) — dependency clues: boto3, litellm, mlflow, pandas, sagemaker-mlflow, tenacity
- examples/sagemaker-endpoint-llm-evaluation/requirements.txt (capture: captured) — dependency clues: datasets, deepeval, litellm, mlflow, ragas, rouge_score, sacrebleu, sagemaker, sagemaker-mlflow
- examples/sagemaker-mlflow-agentcore-runtime/requirements.txt (capture: captured) — dependency clues: alembic, annotated-types, anyio, attrs, authlib, autopep8, beautifulsoup4, bedrock-agentcore, bedrock-agentcore-starter-toolkit, blinker, boto3, botocore, cachetools, certifi, cffi, chardet, charset-normalizer, click, cloudpickle, contourpy
- monitoring/sagemaker-endpoint-llm-monitoring/requirements.txt (capture: captured) — dependency clues: datasets, litellm, mlflow, sagemaker, sagemaker-mlflow
- monitoring/predictiveml-batch-monitoring-pipeline/scripts/requirements.txt (capture: captured) — dependency clues: evidently, mlflow, pandas, sagemaker-mlflow, scikit-learn
- monitoring/predictiveml-endpoint-monitoring/cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 14
- Forks at capture: 20
- Last updated: 2026-10-14T02:18:18Z
- Last pushed: 2026-09-15T12:01:50Z
- Topics: agentic-ai, generative-ai, mlflow, mlops, sagemaker

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aiops-on-amazon-sagemakerai)
- [README](https://github.com/aws-samples/sample-aiops-on-amazon-sagemakerai/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aiops-on-amazon-sagemakerai/issues)
- [Releases](https://github.com/aws-samples/sample-aiops-on-amazon-sagemakerai/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
