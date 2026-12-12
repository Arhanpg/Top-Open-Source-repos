# aws-ia/terraform-aws-eks-blueprints-addons

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-eks-blueprints-addons
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:07:44+00:00

## Project purpose

Terraform module to deploy Kubernetes addons on Amazon EKS clusters.

## Why this project is used

Terraform module which provisions addons on Amazon EKS clusters

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: module "eks_blueprints_addons" {
- Usage: source = "aws-ia/eks-blueprints-addons/aws"
- Usage: version = "~> 1.0" #ensure to update this to the latest/desired version
- Usage: cluster_name = module.eks.cluster_name
- Usage: cluster_endpoint = module.eks.cluster_endpoint
- Usage: cluster_version = module.eks.cluster_version
- Usage: oidc_provider_arn = module.eks.oidc_provider_arn
- Usage: aws-ebs-csi-driver = {

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-eks-blueprints-addons/blob/main/README.md
- README SHA: 5263137cfbfbb7cc31bbe97492ef02085ee08c3f
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: a874c7abadecb4a463910102528c2679349e6ee80f7373b04a3a251d7fb5418f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
