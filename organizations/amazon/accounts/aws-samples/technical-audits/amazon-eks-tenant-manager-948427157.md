# aws-samples/amazon-eks-tenant-manager

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-tenant-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:52:20+00:00

## Project purpose

Managing multiple tenants in a Kubernetes environment can be complex and challenging, especially when dealing with:

## Why this project is used

Streamline your application onboarding on Amazon EKS.

## Core features

- ✅ Automated tenant provisioning: ✅ Automated tenant provisioning
  - Evidence: README.md#Features
- ✅ Resource quota management: ✅ Resource quota management
  - Evidence: README.md#Features
- ✅ Network isolation: ✅ Network isolation
  - Evidence: README.md#Features
- ✅ IAM integration: ✅ IAM integration
  - Evidence: README.md#Features
- ✅ GitOps workflow: ✅ GitOps workflow
  - Evidence: README.md#Features
- ✅ Multi-environment support: ✅ Multi-environment support
  - Evidence: README.md#Features
- ✅ KCL v0.11.1 compatibility: ✅ KCL v0.11.1 compatibility
  - Evidence: README.md#Features

## Technology stack

- Languages: AMPL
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

- Installation Steps: 1. **Install Argo CD**
- Installation Steps: kubectl create namespace argocd
- Installation Steps: kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
- Installation Steps: 2. **Configure KCL Plugin**
- Installation Steps: Create a ConfigMap for the KCL plugin:
- Installation Steps: kubectl apply -f bootstrap/kcl-argocd-plugin.yaml
- Installation Steps: 3. **Patch Argo CD Repo Server**
- Check plugin installation: kubectl -n argocd get configmap kcl-plugin

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-tenant-manager/blob/main/README.md
- README SHA: 5281bf6d9fbb507ee2913c63ab026940161429e6
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 397b28e1985d4117b36e16e427528cf17ab65db8ba0062290af896c1dcc75eb9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
