---
repository: fluxcd/flux2
url: https://github.com/fluxcd/flux2
category: devops-cloud-infrastructure
subcategory: gitops
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod, Apache-2.0 LICENSE and GitOps Toolkit component overview inspected
---

# fluxcd/flux2

**GitHub:** [https://github.com/fluxcd/flux2](https://github.com/fluxcd/flux2)  
**Category:** DevOps, cloud and infrastructure / Kubernetes GitOps toolkit  
**Default branch:** `main`  
**Audit status:** Manual static review of the Flux v2 CLI, GitOps Toolkit APIs/controllers, Go module and license. No Flux bootstrap or Kubernetes reconciliation was executed.

## Technology stack

- **Language/runtime:** Go; root module `github.com/fluxcd/flux2/v2` declares Go 1.27.0.
- **Platform:** Kubernetes API extensions/controllers with CRDs.
- **GitOps Toolkit:** Composable controllers and APIs for sources, Kustomize, Helm, image automation, notifications and reconciliation.
- **Source formats:** Git repositories and OCI artifacts are explicitly named in the README; Helm and Kustomize integrations are central components.
- **Observability:** Prometheus integration and Kubernetes-native status/events.
- **License:** Apache-2.0.

## Core features

- Keeps Kubernetes clusters synchronized with version-controlled configuration and OCI artifacts.
- Automates configuration updates when source repositories or image versions change.
- Provides multi-tenancy and management of multiple Git/OCI sources.
- Uses specialized controllers for source retrieval, Kustomize application, Helm release reconciliation, image reflection/automation and notifications.
- Exposes composable APIs through the GitOps Toolkit rather than requiring a monolithic delivery controller.
- Supports bootstrapping Flux and managing its configuration through the CLI.

## Why and how it is useful

Flux is useful for platform teams that want continuous reconciliation of Kubernetes configuration using Git or OCI-based sources. Its controller-oriented architecture supports GitOps workflows across multiple teams and clusters, while allowing users to adopt only the toolkit components they need.

## Evidence and verification status

- [Upstream README](https://github.com/fluxcd/flux2/blob/main/README.md)
- [Go module](https://github.com/fluxcd/flux2/blob/main/go.mod)
- [LICENSE](https://github.com/fluxcd/flux2/blob/main/LICENSE)
- [GitOps Toolkit documentation](https://fluxcd.io/flux/components/)
- Verified: Go version, Flux v2 architecture, Git/OCI source support, named controller families, Prometheus integration and Apache-2.0 license.
- **Security caveat:** Flux reconciliation has the authority to modify cluster resources. Restrict source credentials, controller service accounts, namespace scope and image automation permissions.
- **Operational caveat:** Reconciliation loops can repeatedly reapply configuration. Debug drift and emergency changes through the GitOps source of truth rather than relying on an out-of-band live patch.
- Not verified: bootstrap behavior, controller compatibility, reconciliation latency, tenant isolation or production operations.
