# aws-samples/amazon-eks-self-managed-node-group

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-self-managed-node-group
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:51:00+00:00

## Project purpose

*Create Amazon Elastic Kubernetes Service (Amazon EKS) self-managed node groups on AWS using HashiCorp Terraform.*

## Why this project is used

Terraform module to create Amazon EKS self-managed node groups on AWS

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: user_data.sh

## Setup and usage

- Usage: This module contains the required resources to deploy an *Amazon EKS self-managed node group* on AWS.
- Usage: To allow the nodes to register with your EKS cluster, you will need to configure the AWS IAM Authenticator (aws-auth) ConfigMap with the node group's IAM role and add the role to the system:bootstrappers and system:nodes Kubernetes RBAC groups. You can use the [kubernetes]() Terraform provider and the [kubernetes_config_map]() resource to manage th

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-self-managed-node-group/blob/main/README.md
- README SHA: 14ed4bb282fe33d304d772b6dc5eb1e4d846a81f
- Manifests: none
- Sampled source files: user_data.sh
- Git tree state: captured
- Evidence fingerprint: f5df3f417cee182f77c99d04ad3f84fd8228645ccf18f5a796c2870aea81e5f3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
