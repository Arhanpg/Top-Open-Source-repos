# GoogleCloudPlatform/cluster-autoscaler

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cluster-autoscaler
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:44:02+00:00

## Project purpose

This repository contains a version of the Kubernetes Cluster Autoscaler used in Google Kubernetes Engine (GKE).

## Why this project is used

This repository contains a version of the Kubernetes Cluster Autoscaler used in Google Kubernetes Engine (GKE).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Python, Makefile, Dockerfile, Go Template, Starlark
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/cel-go, cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/longrunning, cloud.google.com/go/resourcemanager, github.com/GoogleCloudPlatform/gke-networking-api, github.com/GoogleCloudPlatform/k8s-cloud-provider, github.com/Masterminds/semver/v3, github.com/Microsoft/go-winio, github.com/antlr4-go/antlr/v4, github.com/awslabs/operatorpkg, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v7, github.com/cespare/xxhash/v2, github.com/dave/dst, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch/v5, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/typeutils, github.com/go-task/slim-sprig/v3, github.com/gogo/protobuf, github.com/golang/groupcache, github.com/golang/mock, github.com/google/cel-go, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/pprof, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/googlecloudplatform/compute-class-api, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/inconshreveable/mousetrap, github.com/josharian/intern, github.com/json-iterator/go, github.com/kylelemons/godebug, github.com/mailru/easyjson, github.com/mitchellh/hashstructure/v2, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/onsi/ginkgo/v2, github.com/onsi/gomega, github.com/opencontainers/go-digest, github.com/pandatix/go-abnf, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/robfig/cron/v3, github.com/samber/lo, github.com/satori/go.uuid, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/objx, github.com/stretchr/testify, github.com/x448/float16, go.etcd.io/etcd/api/v3, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.uber.org/multierr, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/crypto, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2, google.golang.org/api, google.golang.org/protobuf, gopkg.in/evanphx/json-patch.v4, gopkg.in/inf.v0, gopkg.in/yaml.v3, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog/v2, k8s.io/kube-openapi, k8s.io/utils, sigs.k8s.io/json, sigs.k8s.io/structured-merge-diff/v4, sigs.k8s.io/yaml
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: hack/log-migration/e2e/testdata/actual/main.go, hack/log-migration/e2e/testdata/before/main.go, hack/log-migration/e2e/testdata/expected/main.go, hack/log-migration/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cluster-autoscaler/blob/main/README.md
- README SHA: e1c1e8e632e5ccf8548755f5716a8f7dfae88c73
- Manifests: Dockerfile, go.mod, Makefile, apis/go.mod, builder/Dockerfile, hack/log-migration/go.mod
- Sampled source files: hack/log-migration/e2e/testdata/actual/main.go, hack/log-migration/e2e/testdata/before/main.go, hack/log-migration/e2e/testdata/expected/main.go, hack/log-migration/main.go
- Git tree state: captured
- Evidence fingerprint: 7fe49c76c63f5f717d79347cbc37285faae8bfdc7565bb6027b13d66630d3ce5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
