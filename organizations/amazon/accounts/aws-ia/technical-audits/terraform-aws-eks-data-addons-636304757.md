# aws-ia/terraform-aws-eks-data-addons

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-eks-data-addons
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:13:21+00:00

## Project purpose

Terraform Module: :rocket: Data & AI/ML Kubernetes Add-ons :gear:

## Why this project is used

Terraform Module: Deploy Data/ML Addons Helm Charts on EKS 🚀

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Smarty, Mustache, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: Create Addon with the following example using Terraform registry. Checkout the complete example under test folder.
- Usage: module "eks_data_addons" {
- Usage: source = "aws-ia/eks-data-addons/aws"
- Usage: version = "~> 1.0" # ensure to update this to the latest/desired version
- Usage: oidc_provider_arn = module.eks.oidc_provider_arn

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-eks-data-addons/blob/main/README.md
- README SHA: 54bf61b6f9cf043f6c26f49ac17f1a3cb1d41a62
- Manifests: helm-charts/mlflow-tracking/Dockerfile
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: eafc83bc6b9469866bfea19595cc7404ba8070001139f97a5ab5e220ff5fe0d5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
