# SAP/cap-operator-lifecycle

- Catalogue company: SAP
- GitHub account: [SAP](https://github.com/SAP)
- Repository: https://github.com/SAP/cap-operator-lifecycle
- Default branch inspected: main
- Repository ID: 680218549
- License / content licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary manifests and selected implementation/documentation files inspected; no builds, tests, application runs, cloud calls, cluster deployments or host changes executed.
- Confidence: high for documented purpose/features; medium for compatibility and stack interpretation.

## Project purpose

CAP Operator Lifecycle is the Kubernetes operator manager and Helm-based installer for SAP CAP Operator. It is implemented on SAP's component-operator-runtime framework and integrates with Kyma lifecycle management to install and manage the CAP Operator's Kubernetes resources.

## Why this project is used

Platform teams use it to declaratively install, configure, upgrade and manage the CAP Operator in Kubernetes clusters, including its controller, subscription server, webhook, networking/DNS ingress, certificate management and monitoring components.

## Core features

- **CAPOperator custom resource:** Defines a `CAPOperator` CRD with subscription-server, DNS target/ingress-gateway labels, controller, monitoring and webhook configuration plus status fields.
- **Helm-based resource generation:** The operator loads a chart from a configured manifest directory using a transformable Helm generator and produces Kubernetes resources from Helm templates.
- **Component Operator Runtime reconciliation:** Uses `component.NewReconciler` to reconcile the desired CAPOperator resource into child Kubernetes resources and track status/ownership.
- **Manifest transformations:** Parameter and object transformers adapt generated Helm resources to cluster-specific settings and the operator identity.
- **Subscription server configuration:** The CRD allows subscription-server replica/resources/placement settings, subdomain and certificate manager selection between Gardener and cert-manager.
- **Ingress and DNS configuration:** The CAPOperator spec supports a public DNS target or ingress-gateway labels, enabling the chart to adapt to cluster ingress topology.
- **Controller/webhook resources:** Controller and webhook sub-configurations expose replicas, resources, node selector, affinity, tolerations, topology spread, pod/security context and volume settings.
- **Monitoring controls:** The Monitoring spec can enable Prometheus monitoring for managed components and configure ServiceMonitor selector labels and Grafana settings.

## Technology stack

- Languages: Go, Helm templates/YAML, JSON/YAML CRD schema
- Frameworks/libraries: SAP component-operator-runtime; Kubernetes controller-runtime/client-go; Helm chart/resource generator; Kyma lifecycle manager integration
- Dependencies: github.com/sap/component-operator-runtime v0.3.178, k8s.io/api v0.37.2, k8s.io/apiextensions-apiserver v0.37.2, k8s.io/apimachinery v0.37.2, k8s.io/client-go v0.37.2, sigs.k8s.io/controller-runtime v0.25.3, go.uber.org/zap v1.28.0
- Build/package tools: Go modules; Go 1.27.4 module directive; Docker build/controller image; Helm manifests/chart stored in lifecycle chart repository
- Runtimes: Go 1.27.4 toolchain; Kubernetes API server and controller-runtime
- Databases/storage: Not established / not applicable
- Infrastructure: Kubernetes cluster; Kyma lifecycle manager/component operator runtime; Helm chart templates; Ingress gateway/DNS; Gardener or cert-manager certificate management; Prometheus ServiceMonitor/Grafana
- Platforms: Kubernetes clusters; intended for CAP Operator installation through Kyma/Gardener-oriented platform lifecycle

## Setup and usage

- The README describes this repository as the Helm chart and operator manager used to install CAP Operator; the CAP Operator chart and runtime are managed through component-operator-runtime and Kyma lifecycle manager integration.
- Build or deploy the lifecycle manager with the chart manifest directory supplied through the `manifest-directory` flag; the operator validates that directory and initializes a transformable Helm resource generator.
- Apply the `CAPOperator` custom resource after CRDs are installed. Configure exactly one of `dnsTarget` or `ingressGatewayLabels`, then set subscription-server subdomain/certificate management and optional controller/webhook/monitoring resources.
- The operator's Helm generator applies parameter and object transformers before the Component Operator Runtime reconciler adopts and manages the generated resource set.
- The root go.mod declares Go 1.27.4 and Kubernetes/controller-runtime 0.37.2/0.25.3 dependencies. README, go.mod, main.go, pkg/operator/operator.go and api/v1alpha1/capoperator_types.go were inspected; no Go build, Helm render, CRD apply or cluster reconciliation was executed.

## Limitations and caveats

- This repository is the installer/manager for CAP Operator, not the CAP application runtime or the separate CAP Operator tenant/application controller itself.
- The README is intentionally brief and does not document a full standalone deployment walkthrough; the chart, component-operator-runtime and Kyma lifecycle manager documentation are required to operate it correctly.
- It requires Kubernetes API permissions and a compatible manifest/chart directory, CRDs, ingress/DNS topology and certificate manager configuration.
- The CRD enforces exactly one of `dnsTarget` and `ingressGatewayLabels`; invalid combinations will fail validation.
- The declared Go/Kubernetes dependency versions are current to this repository snapshot and require a compatible toolchain and cluster API version.
- No build, Helm chart render, operator deployment, CRD installation, reconciliation event, certificate issuance or monitoring integration test was run.

## Evidence and provenance

- Upstream README: https://github.com/SAP/cap-operator-lifecycle/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `98b530c505476bc4729152f033d7dc278255c976`
- Build/package metadata inspected: go.mod, main.go, pkg/operator/operator.go, api/v1alpha1/capoperator_types.go
- Selected source/documentation files inspected: README.md, go.mod, main.go, pkg/operator/operator.go, api/v1alpha1/capoperator_types.go, build/controller/Dockerfile
- Company/account mapping: verified in `config/company_accounts.csv`; special licensing and authorship caveats are described above.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
