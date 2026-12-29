# aws-samples/amazon-eks-bottlerocket-mngnodegrp-terraform

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-bottlerocket-mngnodegrp-terraform
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:40:07+00:00

## Project purpose

By default, instances in a managed node group use the latest version of the Amazon EKS optimized Amazon Linux 2 AMI for its cluster. You can choose between standard and GPU variants of the Amazon EKS optimized Amazon Linux 2 AMI. At this point, *Bottlerocket* is not natively supported as a built-in OS choice for managed node groups though, in the future, it will be. Until then, this repo and terraform scripts should provide a reliable set of steps to build a managed node group with Bottlerocket nodes using launch templates.

## Why this project is used

By default, instances in a managed node group use the latest version of the Amazon EKS optimized Amazon Linux 2 AMI for its cluster. You can choose between standard and GPU variants of the Amazon EKS optimized Amazon Linux 2 AMI. At this point, *Bottlerocket* is not natively supported as a built-in OS choice for managed node groups though, in the future, it will be. Until then, this repo and terraform scripts should provide a reliable set of steps to build a managed node group with Bottlerocket nodes using launch templates.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Smarty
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

- Usage Example: * Clone terraform codes in your home directory
- Usage Example: git clone https://github.com/aws-samples/amazon-eks-bottlerocket-mngnodegrp-terraform.git
- Usage Example: * Change directory to amazon-eks-bottlerocket-mngnodegrp-terraform
- Usage Example: cd amazon-eks-bottlerocket-mngnodegrp-terraform
- Usage Example: * Then run init, plan and apply commands.
- Usage Example: terraform apply --auto-approve

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-bottlerocket-mngnodegrp-terraform/blob/main/README.md
- README SHA: f309276c3a9462a1f5eff1966ef52e4d6555d0f9
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 63ee277727f19fdf5a2f541a0530ec65013f2680fde581a9e95ffde88f9f74ed

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
