# GoogleCloudPlatform/deploystack-cost-sentry

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/deploystack-cost-sentry
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:05:27+00:00

## Project purpose

This is a simple solution that uses a Cloud Function to enforce Billing Budget constraints. Namely when you go over budget, any Compute Engine instance with a label of costsentry will be stopped by this system. It uses Pub/Sub to be the bridge between the Budget and Cloud Functions

## Why this project is used

This is a simple solution that uses a Cloud Function to enforce Billing Budget constraints. Namely when you go over budget, any Compute Engine instance with a label of costsentry will be stopped by this system. It uses Pub/Sub to be the bridge between the Budget and Cloud Functions

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/functions, github.com/GoogleCloudPlatform/functions-framework-go, github.com/cloudevents/sdk-go/v2, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/uuid, github.com/googleapis/gax-go/v2, github.com/json-iterator/go, github.com/modern-go/concurrent, github.com/modern-go/reflect2, go.opencensus.io, go.uber.org/atomic, go.uber.org/multierr, go.uber.org/zap, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, google.golang.org/api, google.golang.org/appengine, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/function/cmd/main.go, code/function/cmd/test.sh, code/function/function.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/deploystack-cost-sentry/blob/main/README.md
- README SHA: e4db8b08ea601a5618388b48e63b93b19f60cdc3
- Manifests: code/function/go.mod
- Sampled source files: code/function/cmd/main.go, code/function/cmd/test.sh, code/function/function.go
- Git tree state: captured
- Evidence fingerprint: 29eb3f419f36a6e5aec74fbf668e626503473a23c57eb0f51910fabd1a90a035

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
