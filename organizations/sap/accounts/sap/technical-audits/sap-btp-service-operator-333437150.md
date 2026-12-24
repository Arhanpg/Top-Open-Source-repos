# SAP/sap-btp-service-operator

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/sap-btp-service-operator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:19:22+00:00

## Project purpose

With the SAP BTP service operator, you can consume SAP BTP services from your Kubernetes cluster using Kubernetes-native tools. SAP BTP service operator allows you to provision and manage service instances and service bindings of SAP BTP services so that your Kubernetes-native applications can access and use needed services from the cluster. The SAP BTP service operator is based on the Kubernetes Operator pattern.

## Why this project is used

SAP BTP service operator enables developers to connect Kubernetes clusters to SAP BTP accounts and to consume SAP BTP services within the clusters by using Kubernetes native tools.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: dario.cat/mergo, github.com/Masterminds/semver/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-sprout/sprout, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/uuid, github.com/json-iterator/go, github.com/kelseyhightower/envconfig, github.com/lithammer/dedent, github.com/mitchellh/copystructure, github.com/mitchellh/reflectwalk, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/nxadm/tail, github.com/onsi/ginkgo, github.com/onsi/gomega, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/cast, github.com/spf13/pflag, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/tomb.v1, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, api/common/common.go, api/common/consts.go, api/common/utils/limit_writer.go

## Setup and usage

- Installation and Setup: To deploy the SAP BTP Service Operator, follow these steps:
- Installation and Setup: - Install cert-manager:
- Installation and Setup: - For operator releases v0.1.18 or higher, use cert-manager v1.6.0 or later.
- Installation and Setup: - For releases v0.1.17 or lower, use cert-manager versions below v1.6.0.
- Installation and Setup: - Obtain access credentials:
- Installation and Setup: - Create an instance of the SAP Service Manager service (technical name: service-manager) with the service-operator-access plan.
- Installation and Setup: - **Note**: If the plan is not visible, entitle your subaccount for the SAP Service Manager service. See Configure Entitlements and Quotas for Subaccounts.
- Installation and Setup: - Create a service binding to retrieve credentials. For details, see:

## Limitations and caveats

- SAP Business Technology Platform (SAP BTP) Service Operator for Kubernetes: [](https://api.reuse.software/info/github.com/SAP/sap-btp-service-operator)
- SAP Business Technology Platform (SAP BTP) Service Operator for Kubernetes: [](https://opensource.org/licenses/Apache-2.0)
- SAP Business Technology Platform (SAP BTP) Service Operator for Kubernetes: With the SAP BTP service operator, you can consume SAP BTP services from your Kubernetes cluster using Kubernetes-native tools.
- SAP Business Technology Platform (SAP BTP) Service Operator for Kubernetes: SAP BTP service operator allows you to provision and manage service instances and service bindings of SAP BTP services so that your Kubernetes-native applications can access and use needed services from the cluster.
- SAP Business Technology Platform (SAP BTP) Service Operator for Kubernetes: The SAP BTP service operator is based on the Kubernetes Operator pattern.
- Limitations: Automatic credential rotation cannot be enabled for a backup ServiceBinding (named: original-binding-name- ) which is marked with the services.cloud.sap.com/stale label. This backup service binding was created during the credentials rotation process to facilitate the process.

## Evidence and provenance

- README: https://github.com/SAP/sap-btp-service-operator/blob/main/README.md
- README SHA: 7aa9c229cec98b2e539d23caeaa2345282496405
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: main.go, api/common/common.go, api/common/consts.go, api/common/utils/limit_writer.go
- Git tree state: captured
- Evidence fingerprint: 115e7ffa3b3a9878df719d6b2a56bfc484a21d4958791f954cb3cb96bfc89a16

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
