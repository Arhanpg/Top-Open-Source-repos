# Azure/AppConfiguration-KubernetesProvider

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AppConfiguration-KubernetesProvider
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:46:16+00:00

## Project purpose

Azure App Configuration Kubernetes Provider can construct ConfigMaps and Secrets from key-values and Key Vault references in Azure App Configuration. It enables you to take advantage of Azure App Configuration for the centralized storage and management of your configuration without direct dependency on App Configuration by your applications.

## Why this project is used

Bring your data in Azure App Configuration down to your Kubernetes cluster, available as ConfigMap and Secrets and ready to be consumed by any workload.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Go Template, Dockerfile, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/data/azappconfig/v2, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/Azure/azure-sdk-for-go/sdk/security/keyvault/azsecrets, github.com/Azure/azure-sdk-for-go/sdk/security/keyvault/internal, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/Masterminds/semver/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-task/slim-sprig/v3, github.com/golang-jwt/jwt/v5, github.com/golang/mock, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/json-iterator/go, github.com/kylelemons/godebug, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/browser, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, github.com/stretchr/testify, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml, software.sslmate.com/src/go-pkcs12
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, api/v1/azureappconfigurationprovider_types.go, api/v1/groupversion_info.go, api/v1/zz_generated.deepcopy.go

## Setup and usage

- Installation: Use helm to install Azure App Configuration Kubernetes Provider.
- Installation: helm install azureappconfiguration.kubernetesprovider \
- Installation: oci://mcr.microsoft.com/azure-app-configuration/helmchart/kubernetes-provider \
- Installation: --namespace azappconfig-system \
- Installation: Azure App Configuration Kubernetes Provider is also available as Azure Kubernetes Service (AKS) extension. You can use Azure CLI or Bicep to install the extension on your AKS cluster. See Install Azure App Configuration AKS extension for more information.
- Getting started: Documentation on how to use the Azure App Configuration Kubernetes Provider is available in the following links:
- Getting started: + Use Azure App Configuration in Azure Kubernetes Service
- Getting started: + Use dynamic configuration in Azure Kubernetes Service

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/AppConfiguration-KubernetesProvider/blob/main/README.md
- README SHA: f408196265456d8a52b28a00e0eafba8e26499ac
- Manifests: Dockerfile, go.mod, Makefile, arc/conformance/plugin/Dockerfile
- Sampled source files: cmd/main.go, api/v1/azureappconfigurationprovider_types.go, api/v1/groupversion_info.go, api/v1/zz_generated.deepcopy.go
- Git tree state: captured
- Evidence fingerprint: fa4a241a40337ac4955a8b2a995435babe0d7d52c2db8f99f704a190cb03cddf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
