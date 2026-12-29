# aws-samples/amazon-eks-bottlerocket-nodes-on-graviton2

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-bottlerocket-nodes-on-graviton2
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:41:44+00:00

## Project purpose

In this AWS sample code, we bring Bottlerocket and Graviton2 technologies together by spinning up a Kubernetes cluster running Bottlerocket OS on Graviton2-based worker nodes. As customers start to adopt Graviton2-based EC2 instances, we expect their Kubernetes clusters to have a mix of both Graviton2 as well as x86-based EC2 instances. Hence I’ve chosen to showcase that use case here. We’ll deploy a EKS cluster composed of two Managed Node Groups, one configured with x86-based and the other with Graviton2-based EC2 instance type, both of which utilize Bottlerocket-based AMI.

## Why this project is used

In this AWS sample code, we bring Bottlerocket and Graviton2 technologies together by spinning up a Kubernetes cluster running Bottlerocket OS on Graviton2-based worker nodes. As customers start to adopt Graviton2-based EC2 instances, we expect their Kubernetes clusters to have a mix of both Graviton2 as well as x86-based EC2 instances. Hence I’ve chosen to showcase that use case here. We’ll deploy a EKS cluster composed of two Managed Node Groups, one configured with x86-based and the other with Graviton2-based EC2 instance type, both of which utilize Bottlerocket-based AMI.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Go, Shell, Batchfile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk.aws_codebuild, aws-cdk.aws_codecommit, aws-cdk.aws_codepipeline, aws-cdk.aws_codepipeline_actions, aws-cdk.aws_ec2, aws-cdk.aws_ecr, aws-cdk.aws_eks, aws-cdk.aws_iam, aws-cdk.aws_lambda, aws-cdk.aws_s3, aws-cdk.aws_ssm, aws-cdk.core
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/main.go, cdk/app.py, cdk/build_infra/__init__.py, cdk/build_infra/build_infra_stack.py

## Setup and usage

- Getting started with Bottlerocket on AWS Graviton2: In this AWS sample code, we bring Bottlerocket and Graviton2 technologies together by spinning up a Kubernetes cluster running Bottlerocket OS on Graviton2-based worker nodes. As customers start to adopt Graviton2-based EC2 instances, we expect their Kubernetes clusters to have a mix of both Graviton2 as well as x86-based EC2 instances. Hence I’ve 

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-bottlerocket-nodes-on-graviton2/blob/main/README.md
- README SHA: a54ef8677ae17199dce3c63309e9be5244d704a2
- Manifests: app/Dockerfile, cdk/requirements.txt, cdk/setup.py
- Sampled source files: app/main.go, cdk/app.py, cdk/build_infra/build_infra_stack.py
- Git tree state: captured
- Evidence fingerprint: efe2cff402ef89f81767c107a7065c6cdcd8a808ba0aae0728992e7ef2edbf9a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
