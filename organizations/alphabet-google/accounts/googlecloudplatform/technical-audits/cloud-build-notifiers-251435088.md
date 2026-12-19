# GoogleCloudPlatform/cloud-build-notifiers

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-build-notifiers
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:31:29+00:00

## Project purpose

This repo provides deployable notifier images and sources, as well as libraries for creating new notifiers.

## Why this project is used

Notifier images for Cloud Build, complete with build status filtering and Google Secret Manager integration

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cel.dev/expr, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/bigquery, cloud.google.com/go/cloudbuild, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/longrunning, cloud.google.com/go/monitoring, cloud.google.com/go/secretmanager, cloud.google.com/go/storage, github.com/GoogleCloudPlatform/opentelemetry-operations-go/detectors/gcp, github.com/GoogleCloudPlatform/opentelemetry-operations-go/exporter/metric, github.com/GoogleCloudPlatform/opentelemetry-operations-go/internal/resourcemapping, github.com/antlr4-go/antlr/v4, github.com/apache/arrow/go/v15, github.com/cespare/xxhash/v2, github.com/cncf/xds/go, github.com/containerd/stargz-snapshotter/estargz, github.com/docker/cli, github.com/docker/distribution, github.com/docker/docker-credential-helpers, github.com/envoyproxy/go-control-plane/envoy, github.com/envoyproxy/protoc-gen-validate, github.com/felixge/httpsnoop, github.com/go-jose/go-jose/v4, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/goccy/go-json, github.com/golang/glog, github.com/google/cel-go, github.com/google/flatbuffers, github.com/google/go-cmp, github.com/google/go-containerregistry, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/gorilla/websocket, github.com/klauspost/compress, github.com/klauspost/cpuid/v2, github.com/mitchellh/go-homedir, github.com/opencontainers/go-digest, github.com/opencontainers/image-spec, github.com/pierrec/lz4/v4, github.com/planetscale/vtprotobuf, github.com/sirupsen/logrus, github.com/slack-go/slack, github.com/spiffe/go-spiffe/v2, github.com/stoewer/go-strcase, github.com/vbatts/tar-split, github.com/zeebo/xxh3, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/detectors/gcp, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/sdk/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/exp, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/telemetry, golang.org/x/text, golang.org/x/time, golang.org/x/tools, golang.org/x/xerrors, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v2, gotest.tools/v3, k8s.io/client-go
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bigquery/main.go, githubissues/main.go, googlechat/main.go, http/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-build-notifiers/blob/master/README.md
- README SHA: 5f39d05c7602271563fb968a93cd00921db3c27f
- Manifests: go.mod, bigquery/Dockerfile, githubissues/Dockerfile, googlechat/Dockerfile, http/Dockerfile, slack/Dockerfile
- Sampled source files: bigquery/main.go, githubissues/main.go, googlechat/main.go, http/main.go
- Git tree state: captured
- Evidence fingerprint: bcd6ddade5974312032ad1e62c8231954bfa5290dcce46bdc093a839e5b077b2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
