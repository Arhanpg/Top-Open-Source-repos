# GoogleCloudPlatform/cloud-run-mesh

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-mesh
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:42:35+00:00

## Project purpose

> Cloud Run ASM is an experimental feature which isn't officially supported. We **do not** recommend using this feature in production at this stage.

## Why this project is used

> Cloud Run ASM is an experimental feature which isn't officially supported. We **do not** recommend using this feature in production at this stage.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, github.com/creack/pty, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/uuid, github.com/json-iterator/go, github.com/pkg/sftp, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/text, google.golang.org/api, google.golang.org/genproto, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v2, k8s.io/api, k8s.io/apimachinery, k8s.io/client-go, k8s.io/klog
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/hbone/hbone.go, cmd/hgate/hgate.go, cmd/krun/krun-debug.go, cmd/krun/krun.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-mesh/blob/main/README.md
- README SHA: f82d7a28fb812ccdcd15e12395490e8ec8feb635
- Manifests: go.mod, Makefile, samples/distroless/Dockerfile, samples/fortio/Dockerfile, samples/fortio/Makefile, tools/builder/Dockerfile
- Sampled source files: cmd/hbone/hbone.go, cmd/hgate/hgate.go, cmd/krun/krun-debug.go, cmd/krun/krun.go
- Git tree state: captured
- Evidence fingerprint: a4ffe5ea7c07830a0cb3c66a2bd82783e107a73a1e7aa78126f2714b43c51344

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
