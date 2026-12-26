# GoogleCloudPlatform/config-validator

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/config-validator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:24:00+00:00

## Project purpose

This is a Golang library which provides functionality to evaluate GCP resources against Rego-based policies. It can be used to add config policy support to new projects without having to integrate Rego parsing directly.

## Why this project is used

Golang library which provides functionality to evaluate GCP resources against Rego-based policies

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile, Makefile, Open Policy Agent
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/accesscontextmanager, cloud.google.com/go/asset, cloud.google.com/go/compute, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/longrunning, cloud.google.com/go/orgpolicy, cloud.google.com/go/osconfig, cloud.google.com/go/storage, github.com/OneOfOne/xxhash, github.com/agnivade/levenshtein, github.com/antlr/antlr4/runtime/Go/antlr, github.com/asaskevich/govalidator, github.com/beorn7/perks, github.com/blang/semver/v4, github.com/cenkalti/backoff/v4, github.com/cespare/xxhash/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/evanphx/json-patch, github.com/evanphx/json-patch/v5, github.com/felixge/httpsnoop, github.com/fsnotify/fsnotify, github.com/ghodss/yaml, github.com/go-ini/ini, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-openapi/analysis, github.com/go-openapi/errors, github.com/go-openapi/jsonpointer, github.com/go-openapi/jsonreference, github.com/go-openapi/loads, github.com/go-openapi/spec, github.com/go-openapi/strfmt, github.com/go-openapi/swag, github.com/go-openapi/validate, github.com/go-stack/stack, github.com/gobwas/glob, github.com/gogo/protobuf, github.com/golang/glog, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/cel-go, github.com/google/gnostic, github.com/google/go-cmp, github.com/google/gofuzz, github.com/google/pprof, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/gorilla/mux, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/hashicorp/errwrap, github.com/hashicorp/go-multierror, github.com/imdario/mergo, github.com/inconshreveable/mousetrap, github.com/josharian/intern, github.com/json-iterator/go, github.com/mailru/easyjson, github.com/matttproud/golang_protobuf_extensions, github.com/miekg/dns, github.com/mitchellh/mapstructure, github.com/modern-go/concurrent, github.com/modern-go/reflect2, github.com/munnerz/goautoneg, github.com/oklog/ulid, github.com/open-policy-agent/frameworks/constraint, github.com/open-policy-agent/gatekeeper/v3, github.com/open-policy-agent/opa, github.com/pkg/errors, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/rcrowley/go-metrics, github.com/sirupsen/logrus, github.com/smallfish/simpleyaml, github.com/spf13/cobra, github.com/spf13/pflag, github.com/stoewer/go-strcase, github.com/tchap/go-patricia/v2, github.com/xeipuuv/gojsonpointer, github.com/xeipuuv/gojsonreference, github.com/yashtewari/glob-intersection, go.mongodb.org/mongo-driver, go.opencensus.io, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/internal/retry, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/term
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/server/main.go, main.go, cmd/policy-tool/debug/debug.go, cmd/policy-tool/lint/lint.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/config-validator/blob/master/README.md
- README SHA: 63894da4c9e3f81a6333bb3c56973b321121f817
- Manifests: Dockerfile, go.mod, Makefile, build/policy-tool/Dockerfile, build/proto/Dockerfile
- Sampled source files: cmd/server/main.go, main.go, cmd/policy-tool/debug/debug.go, cmd/policy-tool/lint/lint.go
- Git tree state: captured
- Evidence fingerprint: be99e066f4a383f64d998cd31f552306e433e6f44c421fbcbbbacc70aa406add

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
