# kyma-project/kyma-infrastructure-manager

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/kyma-infrastructure-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:56:23+00:00

## Project purpose

Kyma Infrastructure Manager (KIM) manages the Kyma cluster infrastructure. It's built using the kubebuilder framework.

## Why this project is used

Kyma Infrastructure Manager (KIM) manages the Kyma cluster infrastructure. It's built using the kubebuilder framework.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/Masterminds/semver/v3, github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/elliotchance/orderedmap/v3, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/gabriel-vasile/mimetype, github.com/gardener/cert-management/pkg/apis, github.com/gardener/gardener, github.com/gardener/gardener-extension-provider-alicloud, github.com/gardener/gardener-extension-provider-aws, github.com/gardener/gardener-extension-provider-gcp, github.com/gardener/gardener-extension-provider-openstack, github.com/gardener/gardener-extension-registry-cache, github.com/gardener/gardener-extension-runtime-gvisor, github.com/gardener/gardener/pkg/apis, github.com/gardener/oidc-webhook-authenticator, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/core/json, github.com/go-openapi/go-yaml, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/go-playground/locales, github.com/go-playground/universal-translator, github.com/go-playground/validator/v10, github.com/go-task/slim-sprig/v3, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/json-iterator/go, github.com/kyma-project/lifecycle-manager/api, github.com/kyma-project/registry-cache, github.com/kyma-project/runtime-watcher/listener, github.com/leodido/go-urn, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/open-telemetry/opentelemetry-operator/apis, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/x448/float16, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, istio.io/client-go, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, hack/credentialbindings/main.go, cmd/main_test.go, pkg/auditlog/dedicated_client.go

## Setup and usage

- Installation: 1. Clone the project.
- Installation: git clone https://github.com/kyma-project/infrastructure-manager.git && cd infrastructure-manager/
- Installation: 2. Set the infrastructure-manager image name.
- Installation: export IMG=custom-infrastructure-manager:0.0.1
- Installation: export K3D_CLUSTER_NAME=infrastructure-manager-demo
- Installation: 3. Build the project.
- Installation: 5. Push the image to the registry.
- Installation: k3d cluster create $K3D_CLUSTER_NAME

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/kyma-infrastructure-manager/blob/main/README.md
- README SHA: b13536d6c9c0329cea0967adf2a322976edd2b9b
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/main.go, hack/credentialbindings/main.go, cmd/main_test.go, pkg/auditlog/dedicated_client.go
- Git tree state: captured
- Evidence fingerprint: 5d5a75562307fba34e4f1e4de48e70a394adeb1f877a5fcdf790102f988344e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
