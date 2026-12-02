# aws/amazon-cloudwatch-agent-operator

- Company: Amazon
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/amazon-cloudwatch-agent-operator
- Default branch inspected: main
- Repository ID: 673479242
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/dependency metadata and selected implementation files inspected; no build, test, runtime, API call, deployment, inference or benchmark execution.
- Confidence: high for README/source-described features; medium for dependency and platform interpretation.

## Project purpose

The Amazon CloudWatch Agent Operator is a Go-based Kubernetes operator that manages CloudWatch Agent and OpenTelemetry Collector workloads through Kubernetes custom resources. It is based on the OpenTelemetry Operator.

## Why this project is used

Kubernetes platform teams use it to declare CloudWatch Agent deployments and auto-instrumentation settings as custom resources, allowing the operator to reconcile the desired collector workloads and instrumentation configuration in a cluster.

## Core features

- **AmazonCloudWatchAgent custom resource:** Defines an `AmazonCloudWatchAgent` resource whose spec controls management state, collector resources, node scheduling, replicas/autoscaling, disruption budget, workload mode, volumes and configuration.
- **Multiple collector workload modes:** The CRD documents deployment, daemonset and statefulset modes, with optional ingress exposure for collector receivers.
- **Kubernetes reconciliation:** The AmazonCloudWatchAgentReconciler discovers and manages operator-owned ConfigMaps, Services, ServiceAccounts, Deployments, StatefulSets and DaemonSets.
- **OpenTelemetry instrumentation resource:** An `Instrumentation` custom resource configures OTLP exporter endpoint, resource attributes, context propagators, sampling and environment variables.
- **Language and server auto-instrumentation:** Instrumentation API types include Java, NodeJS, Python, .NET and Go, as well as Apache HTTPD and Nginx configuration.
- **Prometheus and OpenTelemetry ecosystem:** The Go module includes Prometheus Operator/client and OpenTelemetry Collector/SDK dependencies; the README shows Java instrumentation exporting metrics to the CloudWatch Agent OTLP endpoint.
- **Manifest and code generation:** The repository uses Kubebuilder markers and Make targets to generate CRDs/RBAC manifests and deepcopy code.
- **Kubernetes deployment workflow:** README documents `make container` and `make deploy`, with a Kubernetes cluster and cert-manager as prerequisites.

## Technology stack

- Languages: Go, Java/YAML instrumentation examples, Shell/Makefile
- Frameworks/libraries: Kubernetes controller-runtime; Kubebuilder; OpenTelemetry Operator ecosystem; OpenTelemetry Collector; Prometheus Operator
- Dependencies: Kubernetes API/client-go/controller-runtime, OpenTelemetry Collector packages, Prometheus client and operator APIs, AWS SDK dependencies, Gin, Zap, YAML libraries
- Build/package tools: Go modules; Make; Kubebuilder code generation; Docker/container build
- Runtimes: Go 1.26.10 module directive; toolchain 1.27.4
- Databases/storage: Not established / not applicable
- Infrastructure: Kubernetes cluster; cert-manager; CloudWatch Agent; OpenTelemetry Collector/exporter endpoint; Prometheus monitoring integration
- Platforms: Kubernetes; example deployment uses CloudWatch Agent in the amazon-cloudwatch namespace

## Setup and usage

- Create or select a Kubernetes cluster and install cert-manager as documented in the README.
- Build the operator image with `make container`, then deploy the Kubernetes objects with `make deploy`.
- Create an `AmazonCloudWatchAgent` custom resource specifying daemonset/deployment/statefulset mode and the collector configuration, mounts, service account and host resources required for the workload.
- Create an `Instrumentation` custom resource to configure language-specific auto-instrumentation, OTLP exporter endpoint, propagators, sampling and common environment variables.
- Use `make manifests` to regenerate CRDs/RBAC and `make generate` for generated deepcopy code when changing API types.
- README, go.mod, AmazonCloudWatchAgent CRD types, Instrumentation API types and AmazonCloudWatchAgent reconciler were inspected; no operator image, Kubernetes deployment, collector pod or instrumentation injection was run.

## Limitations and caveats

- This is a Kubernetes operator, not the CloudWatch Agent itself; it requires a Kubernetes cluster and cert-manager plus the relevant CloudWatch Agent/container configuration.
- The README's list of Java, Python, .NET and NodeJS describes supported instrumentation targets, not the implementation language of this operator, which is Go.
- The custom-resource schema exposes many workload, volume, ingress, sampling and instrumentation options; actual behaviour depends on compatible cluster versions, CRDs, permissions and deployed collector images.
- No Kubernetes resource was applied, no pod was reconciled, no instrumentation was injected and no telemetry was delivered to CloudWatch in this review.

## Evidence and provenance

- Upstream README: https://github.com/aws/amazon-cloudwatch-agent-operator/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `706926de2d5502561b708075bbf375887ef9acc0`
- Build/dependency manifests inspected: go.mod
- Selected implementation files inspected: apis/v1alpha1/amazoncloudwatchagent_types.go, apis/v1alpha1/instrumentation_types.go, controllers/amazoncloudwatchagent_controller.go, go.mod
- Company/account mapping: verified in `config/company_accounts.csv`; project-specific attribution and licensing caveats are recorded above.
- This is a manual README/manifest/selected-source review, not an exhaustive code, build, test, security, deployment or performance audit.
