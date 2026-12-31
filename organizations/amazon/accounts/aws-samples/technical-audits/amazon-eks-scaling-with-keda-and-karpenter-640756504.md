# aws-samples/amazon-eks-scaling-with-keda-and-karpenter

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-scaling-with-keda-and-karpenter
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:48:25+00:00

## Project purpose

This repository contains the necessary files and instructions to deploy and configure KEDA (Kubernetes-based Event Driven Autoscaling) and Karpenter (Kubernetes Node Autoscaler) on an Amazon Elastic Kubernetes Service (EKS) cluster.

## Why this project is used

This repository contains the necessary files and instructions to deploy and configure KEDA (Kubernetes-based Event Driven Autoscaling) and Karpenter (Kubernetes Node Autoscaler) on an Amazon Elastic Kubernetes Service (EKS) cluster.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/docker-command.sh, app/karpenter/karpenter-mock-sqs-post.py, app/karpenter/karpenter-sqs-reader.py, app/keda/keda-mock-sqs-post.py

## Setup and usage

- Installation: To install KEDA and Karpenter on your AWS EKS cluster, follow these steps:
- Installation: 1. Clone this repository to your local machine or download it as a ZIP file.
- Installation: git clone https://github.com/aws-samples/amazon-eks-scaling-with-keda-and-karpenter.git
- Installation: 2. Navigate to the repository's directory.
- Installation: cd amazon-eks-scaling-with-keda-and-karpenter
- Installation: 3. Update environmentVariables.sh file in /deployment
- Installation: | Variable Name | Description |
- Installation: |-----------------------------|-----------------------------------------------------------------------------------------------------|

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-scaling-with-keda-and-karpenter/blob/main/README.md
- README SHA: 14e89e47beb08cb5c6fb37f899377dd7b5958783
- Manifests: app/karpenter/Dockerfile, app/keda/Dockerfile
- Sampled source files: app/docker-command.sh, app/karpenter/karpenter-mock-sqs-post.py, app/karpenter/karpenter-sqs-reader.py, app/keda/keda-mock-sqs-post.py
- Git tree state: captured
- Evidence fingerprint: 08f698367f873da1db78bdc7119d15f100081eb656bc73b0078ddee3f0896fd9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
