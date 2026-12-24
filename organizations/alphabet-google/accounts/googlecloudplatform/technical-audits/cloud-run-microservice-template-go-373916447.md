# GoogleCloudPlatform/cloud-run-microservice-template-go

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-microservice-template-go
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:44:18+00:00

## Project purpose

A template repository for a Cloud Run microservice, written in Go.

## Why this project is used

A template repository for a Cloud Run microservice, written in Go.

## Core features

- **gorilla/mux**: A request router and dispatcher: **gorilla/mux**: A request router and dispatcher
  - Evidence: README.md#Features
- **Buildpack support** Tooling to build production-ready container images from source code and without a Dockerfile: **Buildpack support** Tooling to build production-ready container images from source code and without a Dockerfile
  - Evidence: README.md#Features
- **Dockerfile**: Container build instructions: **Dockerfile**: Container build instructions
  - Evidence: README.md#Features
- **SIGTERM handler**: Catch termination signal for cleanup before Cloud Run stops the container: **SIGTERM handler**: Catch termination signal for cleanup before Cloud Run stops the container
  - Evidence: README.md#Features
- **Service metadata**: Access service metadata, project Id and region, at runtime: **Service metadata**: Access service metadata, project Id and region, at runtime
  - Evidence: README.md#Features
- **Structured logging w/ Log Correlation** JSON formatted logger, parsable by Cloud Logging, with automatic correlation of container logs to a request log.: **Structured logging w/ Log Correlation** JSON formatted logger, parsable by Cloud Logging, with automatic correlation of container logs to a request log.
  - Evidence: README.md#Features
- **Unit and System tests** Basic unit and system tests setup for the microservice: **Unit and System tests** Basic unit and system tests setup for the microservice
  - Evidence: README.md#Features

## Technology stack

- Languages: Go, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/logging, cloud.google.com/go/longrunning, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang/groupcache, github.com/google/s2a-go, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/gorilla/mux, go.opencensus.io, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, common.sh, handler.go, handler_test.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-microservice-template-go/blob/main/README.md
- README SHA: 17e89acc9aeddef87bdd59bd4cf5e569ad346b31
- Manifests: Dockerfile, go.mod
- Sampled source files: main.go, common.sh, handler.go, handler_test.go
- Git tree state: captured
- Evidence fingerprint: 847598b0eda6ec4aaeb4fc78f3264d50ce91bc709ce67698e0cb9bda2a0b1419

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
