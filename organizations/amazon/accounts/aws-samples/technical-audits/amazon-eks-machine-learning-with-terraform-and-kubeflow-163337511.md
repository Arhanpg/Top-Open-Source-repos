# aws-samples/amazon-eks-machine-learning-with-terraform-and-kubeflow

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-machine-learning-with-terraform-and-kubeflow
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T10:03:35+00:00

## Project purpose

This project provides a **prototypical MLOps solution** on Amazon EKS using a modular, Helm-based approach. It supports comprehensive ML workflows including distributed training, and inference serving. Comprehensive support for agentic applications is under development.

## Why this project is used

MLOps on Amazon EKS

## Core features

- **Modular Architecture**: Enable/disable MLOps components as needed (Airflow, Kubeflow, KServe, Kueue, MLFlow, Slinky Slurm): **Modular Architecture**: Enable/disable MLOps components as needed (Airflow, Kubeflow, KServe, Kueue, MLFlow, Slinky Slurm)
  - Evidence: README.md#Key Features
- **Helm-Based Pipelines**: Execute ML pipeline steps using Helm charts with YAML recipes: **Helm-Based Pipelines**: Execute ML pipeline steps using Helm charts with YAML recipes
  - Evidence: README.md#Key Features
- **Multi-Accelerator Support**: Nvidia GPUs, AWS Trainium, AWS Inferentia with EFA: **Multi-Accelerator Support**: Nvidia GPUs, AWS Trainium, AWS Inferentia with EFA
  - Evidence: README.md#Key Features
- **Distributed Training & Inference**: Multi-node training and inference with popular frameworks: **Distributed Training & Inference**: Multi-node training and inference with popular frameworks
  - Evidence: README.md#Key Features
- **Shared Storage**: EFS and FSx for Lustre with automatic S3 backup: **Shared Storage**: EFS and FSx for Lustre with automatic S3 backup
  - Evidence: README.md#Key Features
- **Auto-Scaling**: Karpenter for GPU/AI chips, Cluster Autoscaler for CPU: **Auto-Scaling**: Karpenter for GPU/AI chips, Cluster Autoscaler for CPU
  - Evidence: README.md#Key Features
- **Service Mesh & Security**: Istio ingress gateway, cert-manager, OAuth2 authentication: **Service Mesh & Security**: Istio ingress gateway, cert-manager, OAuth2 authentication
  - Evidence: README.md#Key Features
- Once the stack status in CloudFormation console is CREATE_COMPLETE, find the ML Ops desktop instance launched in your stack in the Amazon EC2 console, and conne: Once the stack status in CloudFormation console is CREATE_COMPLETE, find the ML Ops desktop instance launched in your stack in the Amazon EC2 console, and connect to the instance using SSH as user ubuntu, using your SSH key pair.
  - Evidence: README.md#Via AWS Console or CLI with --capabilities CAPABILITY_NAMED_IAM
- When you connect using SSH, and you see the message "Cloud init in progress! Logs: /var/log/cloud-init-output.log", disconnect and try later after about 15 minu: When you connect using SSH, and you see the message "Cloud init in progress! Logs: /var/log/cloud-init-output.log", disconnect and try later after about 15 minutes. The desktop installs the Amazon DCV server on first-time startup, and reboots after the install is complete.
  - Evidence: README.md#Via AWS Console or CLI with --capabilities CAPABILITY_NAMED_IAM
- If you see the message ML Ops desktop is enabled!, run the command sudo passwd ubuntu to set a new password for user ubuntu. Now you are ready to connect to the: If you see the message ML Ops desktop is enabled!, run the command sudo passwd ubuntu to set a new password for user ubuntu. Now you are ready to connect to the desktop using the Amazon DCV client
  - Evidence: README.md#Via AWS Console or CLI with --capabilities CAPABILITY_NAMED_IAM
- The build machine desktop uses EC2 user-data to initialize the desktop. Most *transient* failures in the desktop initialization can be fixed by rebooting the de: The build machine desktop uses EC2 user-data to initialize the desktop. Most *transient* failures in the desktop initialization can be fixed by rebooting the desktop.
  - Evidence: README.md#Via AWS Console or CLI with --capabilities CAPABILITY_NAMED_IAM

## Technology stack

- Languages: Python, HCL, Shell, Go Template, Dockerfile, Jupyter Notebook
- Frameworks/libraries: Unknown / not established
- Dependency names: duckdb, fastapi, pydantic, uvicorn
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: containers/overture-api/app/main.py, tutorials/multi-model-gpu-sharing/src/colocation/kai/__main__.py, containers/tritonserver-ray-vllm/resources/server.py, containers/tritonserver-trtllm/resources/server.py

## Setup and usage

- Quick Start (Basic): The basic template automatically discovers the default VPC and its public subnets, creates an S3 bucket for Terraform state and FSx data, deploys a complete EKS cluster, and uses AWS Systems Manager (SSM) Session Manager instead of SSH key pairs.
- Quick Start Setup: To cleanup quickstart setup, use following command:
- Quick Start Setup: cd eks-cluster/terraform/aws-eks-cluster-and-nodegroup
- Quick Start Setup: terraform destroy -var-file=basic.tfvars

## Limitations and caveats

- Example: ./eks-cluster/utils/s3-backend.sh my-mlops-bucket-12345 eks-ml-platform: ./eks-cluster/utils/s3-backend.sh
- Kubeflow Platform (Optional): When enabled, includes:
- Kubeflow Platform (Optional): - Kubeflow Tensorboard
- Kubeflow Platform (Optional): - Kubeflow Central Dashboard (v1.9.2)
- Kubeflow Platform (Optional): Access dashboard via port-forwarding:
- Kubeflow Platform (Optional): sudo kubectl port-forward svc/istio-ingressgateway -n ingress 443:443
- Kubeflow Platform (Optional): 127.0.0.1 istio-ingressgateway.ingress.svc.cluster.local
- Kubeflow Platform (Optional): Login: user@example.com with static password from Terraform output

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-machine-learning-with-terraform-and-kubeflow/blob/master/README.md
- README SHA: ebd4a0b36a04f85791370622945d9ee03585c4b4
- Manifests: containers/aws-samples-maskrcnn/Dockerfile, containers/clm-serve/Dockerfile, containers/megatron-deepspeed/Dockerfile, containers/overture-api/Dockerfile, containers/overture-api/requirements.txt, containers/ray-pytorch-neuronx-vllm/Dockerfile
- Sampled source files: containers/overture-api/app/main.py, tutorials/multi-model-gpu-sharing/src/colocation/kai/__main__.py, containers/tritonserver-ray-vllm/resources/server.py, containers/tritonserver-trtllm/resources/server.py
- Git tree state: captured
- Evidence fingerprint: 6941d79fbda57a4207406be2720a12d7148e3c8a22ae21aab4e338dc007b2ffa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
