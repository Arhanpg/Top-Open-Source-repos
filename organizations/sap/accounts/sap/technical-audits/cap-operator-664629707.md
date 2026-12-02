# SAP/cap-operator

- Company: SAP
- GitHub account: [SAP](https://github.com/SAP)
- Repository: https://github.com/SAP/cap-operator
- Default branch inspected: main
- Repository ID: 664629707
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package metadata and selected implementation files inspected; no build, tests, hardware/device session, API call, cluster deployment or runtime validation executed.
- Confidence: high for documented project purpose/features; medium for compatibility and dependency interpretation.

## Project purpose

SAP CAP Operator is a Kubernetes operator that manages lifecycle operations for multi-tenant SAP Cloud Application Programming Model (CAP) applications, primarily on Gardener-managed Kubernetes clusters.

## Why this project is used

Platform operators use it to declaratively manage CAP application versions, deployments, tenant provisioning/upgrading/deprovisioning, domain and subscription resources, certificates, DNS and related Kubernetes resources through CAP-specific custom resource definitions.

## Core features

- **CAP custom resources and reconciliation:** The controller reconciles CAPApplication, CAPApplicationVersion, CAPTenant and CAPTenantOperation resources and updates their status/conditions as deployment and tenant operations progress.
- **Application version deployment:** The CAPApplicationVersion reconciler validates required BTP service secrets, prepares owner references/finalizers and coordinates workload/service deployment resources, jobs and readiness status.
- **Multi-tenant lifecycle operations:** The CAPTenant controller manages tenant provisioning, upgrading and deprovisioning operations, maps operation results into tenant state, and handles status/events/retries.
- **Tenant operation execution:** The CAPTenantOperation reconciler tracks multi-step operations, creates/tracks Kubernetes Jobs and updates operation status through processing/completed/failed states.
- **Domain, DNS and certificate integration:** The operator coordinates application domain references, Gardener DNS management, cert-manager and Gardener certificate-management resources.
- **Service mesh and networking resources:** The controller imports Istio clients and reconciles networking-related resources including virtual services and network policies as part of CAP application/tenant lifecycle.
- **Prometheus/operator observability:** Uses Prometheus Operator APIs and client metrics/work queues to expose controller reconciliation telemetry.
- **Helm-based deployment and CRDs:** The README points to the separate CAP Operator Lifecycle repository for the Helm chart and states that CRDs can be applied from this repository's `crds` directory.

## Technology stack

- Languages: Go, TypeScript/JavaScript for the documentation website, YAML
- Frameworks/libraries: Kubernetes controller-runtime and client-go; Gardener APIs and client libraries; cert-manager; Istio; Prometheus Operator; Kubernetes Custom Resource Definitions
- Dependencies: Kubernetes API/client-go/apimachinery/apiextensions v0.37.3, sigs.k8s.io/controller-runtime v0.25.3, Gardener cert-management and external-dns-management clients, cert-manager v1.21.3, Istio client-go/API v1.32.0, Prometheus Operator API/client v0.95.2, Prometheus client_golang v1.25.0, Zap logging, JWT/JWK libraries
- Build/package tools: Go modules; Go 1.27.4 module directive; Docker build/controller image; Helm chart maintained in separate cap-operator-lifecycle repository; npm for website
- Runtimes: Go 1.27.4 or compatible toolchain; Kubernetes API server
- Databases/storage: Not established / not applicable
- Infrastructure: Gardener-managed Kubernetes clusters; cert-manager and Gardener certificate management; Gardener external DNS management; Istio service mesh; Prometheus Operator
- Platforms: Kubernetes clusters; Gardener-based multi-tenant CAP platform

## Setup and usage

- The README directs operators to deploy CAP Operator using the Helm chart in the separate `sap/cap-operator-lifecycle` repository and apply the CRDs supplied in this repository's `crds` directory.
- Review the required cluster integrations and permissions for Gardener, cert-manager, Gardener certificate management, external DNS, Istio and Prometheus before deploying the operator.
- Define CAP custom resources for applications, versions, tenants and tenant operations in accordance with the external CAP Operator documentation; the controller reconciles those resources and exposes status conditions/events.
- The root `go.mod` declares Go 1.27.4 and Kubernetes/controller-runtime dependencies; build/controller Dockerfile is present. The website package is a separate documentation frontend.
- README, go.mod, CAP application/version/tenant/tenant-operation reconciliation files, controller orchestrator and deployment/Docker metadata were inspected; no Go build, CRD apply, cluster deployment or tenant lifecycle operation was executed.

## Limitations and caveats

- The README provides only a short overview and delegates installation and usage details to external CAP Operator documentation and the separate lifecycle/Helm repository; the complete supported deployment matrix was not independently established here.
- This is a cluster-level operator that requires Kubernetes API privileges and the relevant Gardener, cert-manager, DNS, Istio and Prometheus integrations; it is not a standalone CAP runtime or application framework.
- The inspected go.mod requires Go 1.27.4 and current Kubernetes API/controller-runtime versions; use a matching toolchain and compatible cluster dependencies.
- Reconciliation is asynchronous and status-driven: CAP service secrets, domain references, application versions, tenant operations and associated resources must reach valid states before an application/tenant is ready.
- No cluster installation, Helm deployment, CRD application, CAP application creation, tenant provisioning, certificate issuance or DNS integration test was run.

## Evidence and provenance

- Upstream README: https://github.com/SAP/cap-operator/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `42b7f2620570e330ad6984dd6a061e4450e75389`
- Manifests/build metadata inspected: go.mod, build/controller/Dockerfile, website/package.json
- Selected implementation files inspected: go.mod, cmd/controller/main.go, internal/controller/controller.go, internal/controller/reconcile-capapplication.go, internal/controller/reconcile-capapplicationversion.go, internal/controller/reconcile-captenant.go, internal/controller/reconcile-captenantoperation.go, build/controller/Dockerfile, website/package.json
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, integration, security, deployment or performance audit.
