# aws-samples/sample-eks-upgrade-gitops-argocd

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-upgrade-gitops-argocd](https://github.com/aws-samples/sample-eks-upgrade-gitops-argocd)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-upgrade-gitops-argocd/blob/main/README.md)
- README blob SHA: 8bea091f7b4d66db923f67bb89341f2d87eb9861
- README bytes captured: 31154
- README truncated at capture limit: False
- Repository ID: 1370922975
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

GitOps-driven Amazon EKS cluster version upgrades using ArgoCD, Terraform, and GitHub Actions, with automated pre-upgrade API deprecation scanning and post-upgrade health validation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:10:24+00:00

### Short excerpt (up to 300 words)

> An upgrade touches three An AWS account with Read these before adapting

### README headings

- Upgrade Amazon EKS clusters using GitOps and Argo CD
- Table of contents
- Architecture
- How the upgrade works
- Repository structure
- Prerequisites
- Cost considerations
- Deployment
- 1. Fork the repository and set your repository URL
- Replace both placeholders in the ApplicationSets and all three tfvars
- 2. Create the Terraform state bucket
- Use a globally-unique name — include your account ID or a random suffix
- 3. Deploy the cluster
- Edit terraform.tfvars: set gitops_repo_url to your fork
- 4. Configure kubectl
- outputs.tf emits the exact command for your cluster
- 5. Register the repository with Argo CD
- 6. Apply the ApplicationSets
- One Application per cluster-config.yaml should appear
- Performing an upgrade
- Validation scripts
- Configuration reference
- Known limitations
- Troubleshooting
- Cleanup
- 1. Remove Argo CD Applications and ApplicationSets
- 2. Destroy all Terraform-managed infrastructure, Argo CD release included
- 3. Empty and delete the state bucket (versioned buckets need versions purged)
- Further reading
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> An upgrade touches three

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Known limitations

> Read these before adapting

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 22,391 |
| Shell | 13,636 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- gitops/addons/Chart.yaml (capture: captured)
- gitops/upgrade-monitor/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-28T16:28:23Z
- Last pushed: 2026-09-28T16:28:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-upgrade-gitops-argocd)
- [README](https://github.com/aws-samples/sample-eks-upgrade-gitops-argocd/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-upgrade-gitops-argocd/issues)
- [Releases](https://github.com/aws-samples/sample-eks-upgrade-gitops-argocd/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
