# GoogleCloudPlatform/cloud-run-button

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-run-button
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:27:48+00:00

## Project purpose

If you have a public repository, you can add this button to your README.md and let anyone deploy your application to [Google Cloud Run][run] with a single click.

## Why this project is used

Let anyone deploy your GitHub repos to Google Cloud Run with a single click

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Python, Shell, Dockerfile, Hack, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: click, cloud.google.com/go, cloud.google.com/go/artifactregistry, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/longrunning, github.com/AlecAivazis/survey/v2, github.com/briandowns/spinner, github.com/cespare/xxhash/v2, github.com/fatih/color, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/kballard/go-shellquote, github.com/mattn/go-colorable, github.com/mattn/go-isatty, github.com/mgutz/ansi, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/term, golang.org/x/text, golang.org/x/time, google-api-python-client, google.golang.org/api, google.golang.org/genproto, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/cloudshell_open/main.go, cmd/instrumentless_test/main.go, cmd/redirector/main.go, cmd/cloudshell_open/api.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-run-button/blob/master/README.md
- README SHA: 4df7d574b923491cd1e149772aabdfe3386f4675
- Manifests: Dockerfile, go.mod, tests/requirements.txt, cmd/redirector/Dockerfile, cmd/redirector/go.mod, tests/empty-appjson/Dockerfile
- Sampled source files: cmd/cloudshell_open/main.go, cmd/instrumentless_test/main.go, cmd/redirector/main.go, cmd/cloudshell_open/api.go
- Git tree state: captured
- Evidence fingerprint: 9ac161f86d7aa4fd712f68db641d55c8fe43bff0cd97e9132d3a8c90ee849be7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
