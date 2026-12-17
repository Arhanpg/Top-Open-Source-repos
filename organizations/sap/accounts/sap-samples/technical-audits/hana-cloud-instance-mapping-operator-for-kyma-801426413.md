# SAP-samples/hana-cloud-instance-mapping-operator-for-kyma

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/hana-cloud-instance-mapping-operator-for-kyma
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:33:46+00:00

## Project purpose

HANA Cloud Instance Mapping Operator automates the HANA Cloud database mapping to a Kyma namespace.

## Why this project is used

HANA Cloud Instance Mapping Operator automates the database mapping to a Kyma namespace in a Kubernetes-native way.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-task/slim-sprig, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/pprof, github.com/google/uuid, github.com/imdario/mergo, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/matttproud/golang_protobuf_extensions/v2, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/errors, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/pflag, go.uber.org/multierr, go.uber.org/zap, golang.org/x/exp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/appengine, google.golang.org/protobuf, gopkg.in/inf.v0, gopkg.in/yaml.v2, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/client-go, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, api/v1/groupversion_info.go, api/v1/hanamapping_types.go, api/v1/zz_generated.deepcopy.go

## Setup and usage

- Usage: First, make sure you have a database (HANA Cloud service instance) in your landscape. One way to provision it is by deploying a ServiceInstance CR like:
- Usage: apiVersion: services.cloud.sap.com/v1
- Usage: kind: ServiceInstance
- Usage: namespace: my-namespace
- Usage: name: my-hana-instance
- Usage: serviceOfferingName: hana-cloud
- Usage: servicePlanName: hana
- Usage: generateSystemPassword: true

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/hana-cloud-instance-mapping-operator-for-kyma/blob/main/README.md
- README SHA: 6f8b19f0d2a721b8e460e11176a95b82e6910377
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/main.go, api/v1/groupversion_info.go, api/v1/hanamapping_types.go, api/v1/zz_generated.deepcopy.go
- Git tree state: captured
- Evidence fingerprint: 0f9f9ba91bdcbcba74a35add7c74bf062a0eaba6063b71c069c1c02e6159c562

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
