# aws-samples/amazon-aurora-call-to-amazon-sagemaker-sample

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-aurora-call-to-amazon-sagemaker-sample
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:25:11+00:00

## Project purpose

This is sample demonstrates a tool that helps organizations to easily access ML services deployed on Amazon SageMaker or Amazon Comprehend. In this sample we use multiple sources such as customer care, order system, financial systems to train, deploy a model and use it to predict business outcomes. Each source may need a different algorithm, e.g. linear regression for classified data, anomaly detection for unclassified data and we’d want to reconcile them.

## Why this project is used

This is sample demonstrates a tool that helps organizations to easily access ML services deployed on Amazon SageMaker or Amazon Comprehend. In this sample we use multiple sources such as customer care, order system, financial systems to train, deploy a model and use it to predict business outcomes. Each source may need a different algorithm, e.g. linear regression for classified data, anomaly detection for unclassified data and we’d want to reconcile them.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook, JavaScript, Shell, TypeScript, PowerShell, Dockerfile, PLpgSQL, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk-lib, aws-cdk.aws-autoscaling-common, aws-cdk.aws_autoscaling, aws-cdk.aws_ec2, aws-cdk.core, boto3, constructs, pytest
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mlops-customer-churn/cdk/aurora-pg/.venv/lib/python3.9/site-packages/pip/__main__.py, mlops-customer-churn/cdk/aurora-pg/.venv/lib/python3.9/site-packages/pip/_internal/cli/main.py, mlops-customer-churn/cdk/aurora-pg/.venv/lib/python3.9/site-packages/pip/_internal/main.py, mlops-customer-churn/cdk/aurora-pg/.venv/lib/python3.9/site-packages/pip/_vendor/certifi/__main__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-aurora-call-to-amazon-sagemaker-sample/blob/master/README.md
- README SHA: 015a751d408a5227907f271326560c314d3e99a0
- Manifests: data-ingestion-from-k8s-and-train/ec2/requirements.txt, data-ingestion-from-k8s-and-train/ec2/setup.py, data-ingestion-from-k8s-and-train/msk-producer/Dockerfile, data-ingestion-from-k8s-and-train/redshift/Dockerfile, data-ingestion-from-k8s-and-train/redshift/requirements.txt, multiplayer-matchmaker/aurora-pg-cdk/requirements.txt
- Sampled source files: mlops-customer-churn/cdk/aurora-pg/.venv/lib/python3.9/site-packages/pip/__main__.py, mlops-customer-churn/cdk/aurora-pg/.venv/lib/python3.9/site-packages/pip/_internal/cli/main.py, mlops-customer-churn/cdk/aurora-pg/.venv/lib/python3.9/site-packages/pip/_internal/main.py, mlops-customer-churn/cdk/aurora-pg/.venv/lib/python3.9/site-packages/pip/_vendor/certifi/__main__.py
- Git tree state: captured
- Evidence fingerprint: 4f4186609e540b962ba33f99c708ef45e4781f0a15f86f8312b4c8511b02324b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
