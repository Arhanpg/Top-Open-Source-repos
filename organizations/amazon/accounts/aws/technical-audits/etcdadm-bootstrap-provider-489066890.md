# aws/etcdadm-bootstrap-provider

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/etcdadm-bootstrap-provider
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T23:54:04+00:00

## Project purpose

1. There are some changes required within CAPI and CAPD for the provisioning of external etcd clusters to work. Checkout this fork+branch locally: https://github.com/mrajashree/cluster-api/tree/etcdadm_bootstrap 2. Modify cluster-api/tilt-settings.json to add this provider: json { "default_registry": "", "provider_repos": ["../../mrajashree/etcdadm-bootstrap-provider"], "enable_providers": ["core","docker", "kubeadm-bootstrap", "kubeadm-control-plane", "etcdadm-bootstrap"], "kustomize_substitutions": { "ETCDADM_BOOTSTRAP_IMAGE": "mrajashree/etcdadm-bootstrap-provider:latest" } }

## Why this project is used

1. There are some changes required within CAPI and CAPD for the provisioning of external etcd clusters to work. Checkout this fork+branch locally: https://github.com/mrajashree/cluster-api/tree/etcdadm_bootstrap 2. Modify cluster-api/tilt-settings.json to add this provider: json { "default_registry": "", "provider_repos": ["../../mrajashree/etcdadm-bootstrap-provider"], "enable_providers": ["core","docker", "kubeadm-bootstrap", "kubeadm-control-plane", "etcdadm-bootstrap"], "kustomize_substitutions": { "ETCDADM_BOOTSTRAP_IMAGE": "mrajashree/etcdadm-bootstrap-provider:latest" } }

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, github.com/Masterminds/semver/v3, github.com/NYTimes/gziphandler, github.com/antlr4-go/antlr/v4, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-task/slim-sprig/v3, github.com/gobuffalo/flect, github.com/google/btree, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/pprof, github.com/google/uuid, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/inconshreveable/mousetrap, github.com/josharian/intern, github.com/json-iterator/go, github.com/kylelemons/godebug, github.com/mailru/easyjson, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stoewer/go-strcase, github.com/x448/float16, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apiextensions-apiserver, k8s.io/apimachinery, k8s.io/apiserver, k8s.io/client-go, k8s.io/cluster-bootstrap, k8s.io/component-base, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/apiserver-network-proxy/konnectivity-client, sigs.k8s.io/cluster-api, sigs.k8s.io/controller-runtime, sigs.k8s.io/json, sigs.k8s.io/randfill, sigs.k8s.io/structured-merge-diff/v6, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, pkg/userdata/bottlerocket/const.go, pkg/userdata/bottlerocket/etcd_init.go, pkg/userdata/bottlerocket/etcd_join.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws/etcdadm-bootstrap-provider/blob/main/README.md
- README SHA: badb89508637835a2f32fe92b20115b3289d1a43
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: main.go, pkg/userdata/bottlerocket/const.go, pkg/userdata/bottlerocket/etcd_init.go, pkg/userdata/bottlerocket/etcd_join.go
- Git tree state: captured
- Evidence fingerprint: 936f11ab60e49c5bd92040ed85fc32fb1fb8721060d37113a130f37a86475b91

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
