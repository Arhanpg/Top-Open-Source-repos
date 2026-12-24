# GoogleCloudPlatform/cloud-run-proxy

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-proxy
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:51:13+00:00

## Project purpose

**📣 The Cloud Run Proxy functionality is now bundled in the Cloud SDK 🎉!**

## Why this project is used

Local proxy for authenticating requests to Cloud Run

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go/compute/metadata, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/s2a-go, github.com/googleapis/enterprise-certificate-proxy, go.opencensus.io, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sys, golang.org/x/text, google.golang.org/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, internal/version/version.go, main_test.go

## Setup and usage

- Usage: Note: you must install and authenticated to the [Google Cloud
- Usage: SDK](https://cloud.google.com/sdk) (gcloud) for the proxy to pull your
- Usage: authentication token. You local user must also have Cloud Run Invoker
- Usage: permissions on the target service.
- Usage: 1. Install the proxy from the Releases page or manually:
- Usage: go install github.com/GoogleCloudPlatform/cloud-run-proxy@main
- Usage: cloud-run-proxy -host https://my-service.a.run.app
- Usage: 1. Point your browser or curl at http://localhost:8080!

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-proxy/blob/main/README.md
- README SHA: 3d71b68435a0de486c01bea656c6bc0fd8de25c3
- Manifests: go.mod
- Sampled source files: main.go, internal/version/version.go, main_test.go
- Git tree state: captured
- Evidence fingerprint: aa84c9c54c72001ddc4907c2ab99e8494a36fa24225a5efa40ca23cdea6b1b3c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
