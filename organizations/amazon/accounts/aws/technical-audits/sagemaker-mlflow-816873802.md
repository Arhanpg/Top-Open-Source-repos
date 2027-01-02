# aws/sagemaker-mlflow

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/sagemaker-mlflow
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:50:24+00:00

## Project purpose

This plugin generates Signature V4 headers in each outgoing request to the Amazon SageMaker with MLflow capability, determines the URL of capability to connect to tracking servers, and registers models to the SageMaker Model Registry. It generates a token with the SigV4 Algorithm that the service will use to conduct Authentication and Authorization using AWS IAM.

## Why this project is used

This plugin generates Signature V4 headers in each outgoing request to the Amazon SageMaker with MLflow capability, determines the URL of capability to connect to tracking servers, and registers models to the SageMaker Model Registry. It generates a token with the SigV4 Algorithm that the service will use to conduct Authentication and Authorization using AWS IAM.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: sagemaker_mlflow/__init__.py, sagemaker_mlflow/auth.py, sagemaker_mlflow/auth_client.py, sagemaker_mlflow/auth_provider.py

## Setup and usage

- Installation: To install this plugin (lightweight, depends on mlflow-skinny):
- Installation: pip install sagemaker-mlflow
- Installation: To install with the full mlflow dependency set:
- Installation: pip install sagemaker-mlflow[full]
- Installation: > **Note:** The default install depends on mlflow-skinny. Most of the plugin
- Installation: > (tracking store, auth provider, artifact repository, presigned uploads) works
- Installation: > under skinny. The access-control admin client,
- Installation: > SageMakerMlflowAuthClient, is the exception:

## Limitations and caveats

- Register an IAM role as an MLflow user and promote it to Platform Admin.: client.create_user("arn:aws:iam::123456789012:role/AliceDSRole")
- Register an IAM role as an MLflow user and promote it to Platform Admin.: client.update_user_admin("arn:aws:iam::123456789012:role/AliceDSRole", is_admin=True)

## Evidence and provenance

- README: https://github.com/aws/sagemaker-mlflow/blob/main/README.md
- README SHA: 4a71b6510c4d4fabc0ace9030c7b945bddc9dbcc
- Manifests: pyproject.toml, setup.py
- Sampled source files: sagemaker_mlflow/__init__.py, sagemaker_mlflow/auth.py, sagemaker_mlflow/auth_client.py, sagemaker_mlflow/auth_provider.py
- Git tree state: captured
- Evidence fingerprint: 01ca4f19f7c6cd94aa63837bb0724868fb595718163fc3bf99c046a9e96a9d1a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
