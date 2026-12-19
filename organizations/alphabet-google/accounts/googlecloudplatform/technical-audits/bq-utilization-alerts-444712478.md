# GoogleCloudPlatform/bq-utilization-alerts

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/bq-utilization-alerts
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:24:46+00:00

## Project purpose

Copyright 2021 Google LLC

## Why this project is used

A serverless bot which periodically checks configured BigQuery capacity commitments, reservations and assignments against actual slot consumption of running jobs and reports findings to Slack/Google Chat.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/bigquery, cloud.google.com/go/compute, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/storage, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/go-cmp, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, go.opencensus.io, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/xerrors, google.golang.org/api, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.go, src/statequery/assignments.go, src/statequery/cache.go, src/statequery/jobs.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/bq-utilization-alerts/blob/main/README.md
- README SHA: 73bd099997e246cd23e66489e49c0c3f98be787e
- Manifests: Makefile, src/Dockerfile, src/go.mod
- Sampled source files: src/main.go, src/statequery/assignments.go, src/statequery/cache.go, src/statequery/jobs.go
- Git tree state: captured
- Evidence fingerprint: 12622fd0567f903c4ffdbde0ec7b161db7102b4eb4f38ec5eb981c6eee10fbe3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
