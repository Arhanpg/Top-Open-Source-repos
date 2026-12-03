---
repository: argoproj/argo-cd
url: https://github.com/argoproj/argo-cd
category: devops-cloud-infrastructure
subcategory: gitops
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod, Apache-2.0 LICENSE and GitOps architecture description inspected
---

# argoproj/argo-cd

**GitHub:** [https://github.com/argoproj/argo-cd](https://github.com/argoproj/argo-cd)  
**Category:** DevOps, cloud and infrastructure / GitOps continuous delivery  
**Default branch:** `master`  
**Audit status:** Manual static review of the Kubernetes GitOps controller, Go module, supported configuration sources and license. No Argo CD instance or cluster deployment was created.

## Technology stack

- **Language/runtime:** Go; root `go.mod` declares Go 1.27.0 and module `github.com/argoproj/argo-cd/v3`.
- **Platform:** Kubernetes controllers and APIs.
- **Configuration sources:** Git repositories, Helm charts and Kustomize sources, with additional repository/provider integrations.
- **Interfaces:** Web UI, CLI, API server and Kubernetes custom resources.
- **Core dependencies:** Kubernetes client libraries, Git, authentication/OIDC, policy/RBAC and notification integrations.
- **License:** Apache-2.0.

## Core features

- Implements declarative GitOps continuous delivery for Kubernetes.
- Treats Git as the source of truth for application manifests and desired cluster state.
- Continuously compares desired state with live cluster state and reports differences.
- Supports automated or manual synchronization, health assessment and deployment history.
- Provides multi-application management through ApplicationSet and templated application generation.
- Integrates with Helm, Kustomize, plugins, RBAC, SSO/OIDC and notifications.
- Includes a web dashboard, CLI and API for viewing and operating deployments.

## Why and how it is useful

Argo CD is useful for teams that want application delivery to be version-controlled, auditable and continuously reconciled against Kubernetes clusters. A Git change can become the reviewed deployment input, while Argo CD handles drift detection and synchronization. It complements CI pipelines: CI builds/tests artifacts, while Argo CD applies the desired configuration to clusters.

## Evidence and verification status

- [Upstream README](https://github.com/argoproj/argo-cd/blob/master/README.md)
- [Go module](https://github.com/argoproj/argo-cd/blob/master/go.mod)
- [LICENSE](https://github.com/argoproj/argo-cd/blob/master/LICENSE)
- [Official documentation](https://argo-cd.readthedocs.io/)
- Verified: GitOps positioning, Go module/version, Kubernetes integrations, declarative sync model and Apache-2.0 license.
- **Security caveat:** Argo CD holds credentials and can apply cluster-level changes. Use scoped repository credentials, least-privilege service accounts, RBAC, protected branches and approval controls for production environments.
- **Operational caveat:** Automated sync and pruning can change or remove live resources. Review sync policies, resource exclusions and deletion behavior before enabling automation.
- Not verified: cluster compatibility, reconciliation correctness, multi-tenancy isolation, RBAC security or production deployment.
