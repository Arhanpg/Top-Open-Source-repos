# GoogleCloudPlatform/cloud-run-release-manager

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-release-manager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:54:42+00:00

## Project purpose

The Cloud Run Release Manager provides an automated way to gradually roll out new versions of your Cloud Run services. By using metrics, it automatically decides to slowly increase traffic to a new version or roll back to the previous one.

## Why this project is used

[EXPERIMENTAL] Automated canary rollout tool for Cloud Run services.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/pubsub, github.com/TV4/logrus-stackdriver-formatter, github.com/go-stack/stack, github.com/jonboulle/clockwork, github.com/mattn/go-isatty, github.com/pkg/errors, github.com/sirupsen/logrus, github.com/stretchr/testify, google.golang.org/api
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/operator/main.go, cmd/operator/rollout.go, cmd/operator/server.go, cmd/operator/service.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-release-manager/blob/main/README.md
- README SHA: 5d41c1846194cdc470c63ab0e74f26c5f93827bc
- Manifests: Dockerfile, go.mod
- Sampled source files: cmd/operator/main.go, cmd/operator/rollout.go, cmd/operator/server.go, cmd/operator/service.go
- Git tree state: captured
- Evidence fingerprint: 04193998c2d927a53fe00e59d03bdd2530d9e88d69edbbad5d69497563cc9dbd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
