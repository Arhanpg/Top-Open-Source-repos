# GoogleCloudPlatform/cloud-run-pubsub-pull

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-pubsub-pull
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:52:58+00:00

## Project purpose

This directory contains example code for autoscaling a Cloud Run service or worker pool that consumes messages from a Cloud Pub/Sub topic using a pull subscription based on utilization reported by the consumer instances.

## Why this project is used

Example code for autoscaling a Cloud Run service or worker pool that consumes messages from a Cloud Pub/Sub topic using a pull subscription based on utilization reported by the consumer instances.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/pubsub, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang/glog, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, go.opencensus.io, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/exampleconsumer/main.go, cmd/scaler/main.go, cmd/worker/main.go, api/api.go

## Setup and usage

- Shutting down usage to stop billing: Usage and billing can be stopped two ways: deleting the billed Cloud Run
- Shutting down usage to stop billing: resources or disabling billing for the whole project.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-pubsub-pull/blob/master/README.md
- README SHA: 0492b794e546a57b753a05992d48a2d717c8c692
- Manifests: go.mod
- Sampled source files: cmd/exampleconsumer/main.go, cmd/scaler/main.go, cmd/worker/main.go, api/api.go
- Git tree state: captured
- Evidence fingerprint: e5f262337b1033fa4004098ea91f8c883163375ec8d039c213f8a90f59753cc0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
