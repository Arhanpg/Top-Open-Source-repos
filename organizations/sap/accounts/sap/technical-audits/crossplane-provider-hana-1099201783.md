# SAP/crossplane-provider-hana

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/crossplane-provider-hana
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:34:18+00:00

## Project purpose

crossplane-provider-hana is a Crossplane Provider for managing SAP HANA resources.

## Why this project is used

Crossplane provider for SAP HANA

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Go Template, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/DATA-DOG/go-sqlmock, github.com/Microsoft/go-winio, github.com/SAP/go-hdb, github.com/SAP/sap-btp-service-operator, github.com/alecthomas/kingpin/v2, github.com/alecthomas/units, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cespare/xxhash/v2, github.com/containerd/errdefs, github.com/containerd/errdefs/pkg, github.com/crossplane-contrib/xp-testing, github.com/crossplane/crossplane-runtime/v2, github.com/crossplane/crossplane-tools, github.com/crossplane/crossplane/apis/v2, github.com/dave/jennifer, github.com/davecgh/go-spew, github.com/distribution/reference, github.com/docker/go-connections, github.com/docker/go-units, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/fxamacker/cbor/v2, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-logr/zapr, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/swag, github.com/go-openapi/swag/cmdutils, github.com/go-openapi/swag/conv, github.com/go-openapi/swag/fileutils, github.com/go-openapi/swag/jsonutils, github.com/go-openapi/swag/loading, github.com/go-openapi/swag/mangling, github.com/go-openapi/swag/netutils, github.com/go-openapi/swag/pools, github.com/go-openapi/swag/stringutils, github.com/go-openapi/swag/typeutils, github.com/go-openapi/swag/yamlutils, github.com/gobuffalo/flect, github.com/google/gnostic-models, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/uuid, github.com/gorilla/websocket, github.com/inconshreveable/mousetrap, github.com/json-iterator/go, github.com/klauspost/compress, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/moby/docker-image-spec, github.com/moby/moby/api, github.com/moby/moby/client, github.com/moby/spdystream, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pkg/errors, github.com/pmezard/go-difflib, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/samber/lo, github.com/sirupsen/logrus, github.com/spf13/afero, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stretchr/testify, github.com/vladimirvivien/gexe, github.com/x448/float16, github.com/xhit/go-str2duration/v2, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, go.uber.org/multierr, go.uber.org/zap, go.yaml.in/yaml/v2, go.yaml.in/yaml/v3, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/telemetry, golang.org/x/term, golang.org/x/text, golang.org/x/time, golang.org/x/tools, gomodules.xyz/jsonpatch/v2
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/provider/main.go, apis/admin/admin.go, apis/admin/v1alpha1/auditpolicy_types.go, apis/admin/v1alpha1/certificate_types.go

## Setup and usage

- Installation: 1. Install Crossplane on your Kubernetes cluster:
- Installation: helm repo add crossplane-stable https://charts.crossplane.io/stable
- Installation: helm install crossplane \
- Installation: --namespace crossplane-system \
- Installation: --create-namespace crossplane-stable/crossplane
- Installation: 2. Install the HANA provider:
- Installation: kubectl apply -f - <<EOF
- Installation: apiVersion: pkg.crossplane.io/v1

## Limitations and caveats

- Security / Disclosure: If you find any bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/crossplane-provider-hana/blob/main/README.md
- README SHA: a074c9dc889e82e03ae6830899b2a82ef367c594
- Manifests: go.mod, Makefile, cluster/Dockerfile, cluster/images/provider-hana/Dockerfile, cluster/images/provider-hana/Makefile
- Sampled source files: cmd/provider/main.go, apis/admin/admin.go, apis/admin/v1alpha1/auditpolicy_types.go, apis/admin/v1alpha1/certificate_types.go
- Git tree state: captured
- Evidence fingerprint: 7be2c344f6440b67dacf3b76ef88f3e2205960d454b84465ed0f6a2f107ad056

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
