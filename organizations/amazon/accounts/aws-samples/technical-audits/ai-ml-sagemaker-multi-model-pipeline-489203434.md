# aws-samples/ai-ml-sagemaker-multi-model-pipeline

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/ai-ml-sagemaker-multi-model-pipeline
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:58:50+00:00

## Project purpose

This project has two (2) components: (1) container - custom Docker image with custom Decision Tree algorithm using scikit-learn with hyperpameter tuning support, and (2) sagemaker-pipeline - a SageMaker pipeline that supports two (2) algorithms: XGBoost on SageMaker container and Decision Tree on custom container built from the first component. The pipeline imports the data from an S3 bucket for ML training using SageMaker Data Wrangler. The pipeline also supports SageMaker HyperParameter Tuning. The best performing model in terms of RPC is then registered to the model registry, ready for inference deployment.

## Why this project is used

A SageMaker pipeline that generates a classification model and trains diabetic patients data from S3 using Data Wrangler. The pipeline uses both an algorithm from a custom container and a SageMaker container.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: container/build_and_push.sh, container/decision_trees/predictor.py, container/decision_trees/wsgi.py, container/local_test/predict.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: This sample code is not designed for production deployment out-of-the-box, so further security enhancements may need to be added according to your own requirements before pushing to production. Security recommendations include, but are not limited to, the following:
- Security: - Use a more defined IAM permission for service roles
- Security: - Use interface / gateway VPC endpoints to prevent communication traffic from traversing public network
- Security: - Use S3 VPC endpoint policy which controls access to specified Amazon S3 buckets only
- Security: AmazonSageMakerServiceCatalogProductsUseRole-diabetes with AmazonSageMakerFullAccess. This is required as we are creating a custom SageMaker image.
- Security: diabetes-project-with-mlops.ipynb and diabetes-project.ipynb have been tested in a SageMaker notebook instance that is using a kernel with Python 3.7 installed. This SageMaker notebook is attached with an IAM role with an in-line policy.

## Evidence and provenance

- README: https://github.com/aws-samples/ai-ml-sagemaker-multi-model-pipeline/blob/main/README.md
- README SHA: 28a64ad19b3cb03c3d75e45b6780dc403a92ba8c
- Manifests: container/Dockerfile, sagemaker-pipeline/setup.py
- Sampled source files: container/build_and_push.sh, container/decision_trees/predictor.py, container/decision_trees/wsgi.py, container/local_test/predict.sh
- Git tree state: captured
- Evidence fingerprint: d855b2ee8d883e6308a2e96cab5597f01770e79b8242535ae996ccde92813345

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
