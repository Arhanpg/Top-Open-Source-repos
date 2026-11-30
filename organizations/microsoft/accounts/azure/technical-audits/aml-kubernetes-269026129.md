# Azure/AML-Kubernetes

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AML-Kubernetes
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T15:57:11+00:00

## Project purpose

As part of Azure Machine Learning (AzureML) service capabilities, AzureML Kubernetes extends AzureML service capabilities seamlessly from Azure cloud setting to any infrastructure across on-premises, multicloud, and the edge. With a simple AzureML extension deployment, you can instantly onboard your teams of ML professionals with productivity tools for full ML lifecycle, and have access to both Azure managed compute and customer managed Kubernetes anywhere. Your teams of ML professionals are flexible to build, train, and deploy models wherever and whenever business requires so and get consistent ML experience across different infrastructures.

## Why this project is used

AzureML customer managed k8s compute samples

## Core features

- Run training or inference workload with custom instance types for resource efficiency: Run training or inference workload with custom instance types for resource efficiency
  - Evidence: README.md#Supported AzureML built-in features and unique features for Kubernetes
- Train model with PV/PVC storage mount: Train model with PV/PVC storage mount
  - Evidence: README.md#Supported AzureML built-in features and unique features for Kubernetes
- Assign managed identity to the compute: Assign managed identity to the compute
  - Evidence: README.md#Supported AzureML built-in features and unique features for Kubernetes
- Use managed identity for your endpoint: Use managed identity for your endpoint
  - Evidence: README.md#Supported AzureML built-in features and unique features for Kubernetes
- Custom container registry support: Custom container registry support
  - Evidence: README.md#Supported AzureML built-in features and unique features for Kubernetes
- Multiple AzureML workspaces share the same Kubernetes cluster: Multiple AzureML workspaces share the same Kubernetes cluster
  - Evidence: README.md#Supported AzureML built-in features and unique features for Kubernetes
- Deploy model using custom container with built-in model or entry script. In this case, the model and the entry scripts will stay on-premises localy and not uplo: Deploy model using custom container with built-in model or entry script. In this case, the model and the entry scripts will stay on-premises localy and not uploaded to Azure cloud.
  - Evidence: README.md#Supported AzureML built-in features and unique features for Kubernetes

## Technology stack

- Languages: Python, Shell, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/amlarc-tool.sh, .github/convert.py, .github/run_pipeline.py, files/deploy-amlarc.sh

## Setup and usage

- Getting started: Getting started with AzureML anywhere is easy with following steps:
- Getting started: 1. Deploy AzureML extension
- Getting started: 1. Attach Kubernetes cluster to AzureML workspace and create a compute target
- Getting started: 1. Train image classification model with AzureML CLI v2
- Getting started: 1. Deploy a trained image classification model
- Getting started: 1. Troubleshooting guide

## Limitations and caveats

- Limitations and known issues: deploy-safe-rollout-kubernetes-online-endpoints.sh|[](https://github.com/Azure/azureml-examples/actions/workflows/cli-scripts-deploy-safe-rollout-kubernetes-online-endpoints.yml)
- Limitations and known issues: |kubernetes-online-endpoints-safe-rollout|[](https://github.com/Azure/azureml-examples/actions/workflows/sdk-endpoints-online-kubernetes-kubernetes-online-endpoints-safe-rollout.yml)|
- Limitations and known issues: |kubernetes-online-endpoints-simple-deployment|[](https://github.com/Azure/azureml-examples/actions/workflows/sdk-endpoints-online-kubernetes-kubernetes-online-endpoints-simple-deployment.yml)| -->

## Evidence and provenance

- README: https://github.com/Azure/AML-Kubernetes/blob/master/README.md
- README SHA: 45ba6fc842eaf9b895921366f25390884fc51e56
- Manifests: none
- Sampled source files: .github/amlarc-tool.sh, .github/convert.py, .github/run_pipeline.py, files/deploy-amlarc.sh
- Git tree state: captured
- Evidence fingerprint: 46f3a8c949bc23f8e97fbbadf7b5e383aa1985fba6af67f9b6e5da966f173823

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
