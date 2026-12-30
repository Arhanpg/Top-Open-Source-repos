# aws-samples/amazon-eks-kubeflow-multitenancy

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-kubeflow-multitenancy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:59:23+00:00

## Project purpose

he Kubeflow project (https://www.kubeflow.org/) is dedicated to making deployments of machine learning (ML) workflows on Kubernetes simple, portable and scalable. The project’s goal is not to recreate other services, but to provide a straightforward way to deploy best-of-breed open-source systems for ML to diverse infrastructures. In this blogpost, we will explore how to deploy Kubeflow on Amazon Elastic Kubernetes Service (https://aws.amazon.com/eks/) and how to achieve multi-user isolation using Amazon Cognito and ADFS. A lot of our enterprise customers have the necessity to integrate Kubeflow with their existing authentication mechanism and we will walk you through the process of achieving this using Amazon Cognito and ADFS to achieve isolation of notebooks, experiments etc. between various users/user groups. To get an overview of Kubeflow multi-tenancy please refer the documentation 

## Why this project is used

he Kubeflow project (https://www.kubeflow.org/) is dedicated to making deployments of machine learning (ML) workflows on Kubernetes simple, portable and scalable. The project’s goal is not to recreate other services, but to provide a straightforward way to deploy best-of-breed open-source systems for ML to diverse infrastructures. In this blogpost, we will explore how to deploy Kubeflow on Amazon Elastic Kubernetes Service (https://aws.amazon.com/eks/) and how to achieve multi-user isolation using Amazon Cognito and ADFS. A lot of our enterprise customers have the necessity to integrate Kubeflow with their existing authentication mechanism and we will walk you through the process of achieving this using Amazon Cognito and ADFS to achieve isolation of notebooks, experiments etc. between various users/user groups. To get an overview of Kubeflow multi-tenancy please refer the documentation 

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Smarty, HCL, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, eks-token, kubernetes, rsa, urllib3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: lambdas/kf_profile_manager/build.sh, lambdas/kf_profile_manager/index.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-kubeflow-multitenancy/blob/main/README.md
- README SHA: 1b8a263e370850485e7cad54e172538c50e05c90
- Manifests: lambdas/kf_profile_manager/requirements.txt
- Sampled source files: lambdas/kf_profile_manager/build.sh, lambdas/kf_profile_manager/index.py
- Git tree state: captured
- Evidence fingerprint: 9066c9dca053c3f096bd679c94bfed902b654c92500d00cd6102ad8c03363688

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
