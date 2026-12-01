# GoogleCloudPlatform/agent-substrate-workshop

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/agent-substrate-workshop
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T19:03:26+00:00

## Project purpose

Hands-on workshop curriculum for building, operating, and governing stateful AI agent fleets on Agent Substrate (v1.0.0) on Google Kubernetes Engine (GKE).

## Why this project is used

Hands-on workshop curriculum for building, operating, and governing stateful AI agent fleets on Agent Substrate (v1.0.0) on Google Kubernetes Engine (GKE).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, JavaScript, Go Template, CSS, HTML, Python, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, github.com/a2aproject/a2a-go/v2, github.com/beorn7/perks, github.com/cenkalti/backoff/v5, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/google/go-cmp, github.com/google/jsonschema-go, github.com/google/s2a-go, github.com/google/safehtml, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/gorilla/websocket, github.com/grpc-ecosystem/grpc-gateway/v2, github.com/kylelemons/godebug, github.com/modelcontextprotocol/go-sdk, github.com/munnerz/goautoneg, github.com/prometheus/client_golang, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, github.com/segmentio/asm, github.com/segmentio/encoding, github.com/spf13/pflag, github.com/yosida95/uritemplate/v3, go.ate.dev/substrate, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/exporters/otlp/otlptrace, go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracehttp, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/sdk, go.opentelemetry.io/otel/trace, go.opentelemetry.io/proto/otlp, go.yaml.in/yaml/v2, golang.org/x/crypto, golang.org/x/mod, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/adk/v2, google.golang.org/api, google.golang.org/genai, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, gopkg.in/yaml.v3, rsc.io/omap, rsc.io/ordered, sigs.k8s.io/yaml
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gemini-platform/app/cmd/agent/main.go, gemini-platform/app/cmd/evalrunner/main.go, gemini-platform/app/cmd/ledger-api/main.go, gemini-platform/app/cmd/ledger-verify/main.go

## Setup and usage

- Quick Start: Each workshop is self-contained with its own configuration, manifests, solutions, and tests.

## Limitations and caveats

- Gemini platform: Enterprise AI Agents on GKE: Build, upgrade, govern, trace, and evaluate a stateful **ADK Go v2** (google.golang.org/adk/v2) **Platform SRE Triage Agent** running inside an **Agent Substrate (v1.0.0)** gVisor Actor on GKE, integrated across the Actor Boundary with **Gemini platform**. In ~95 minutes across 8 modules:
- Gemini platform: Enterprise AI Agents on GKE: - Enforce the **Actor Boundary**: a 100% keyless, default-deny gVisor Incident Actor communicating strictly through an always-on **Governed Broker** (sre-gateway) serving a Google Cloud Console-styled **Incident Console**.
- Gemini platform: Enterprise AI Agents on GKE: - Zero-wake state inspection with **Gemini Sessions** and cross-rollout / sibling-actor knowledge retention with **Gemini Memory Bank**.
- Gemini platform: Enterprise AI Agents on GKE: - Dynamic, zero-rebuild runtime diagnostic tool delivery with SHA-256-verified **Skill Registry** procedural skill bundles (v1 -> v2).
- Gemini platform: Enterprise AI Agents on GKE: - A2A Agent Card publishing and MCP server discovery with **Agent Registry**, pausing high-blast-radius actions at an ADK **Remediation Gate** that suspends the Actor to Cloud Storage (0 vCPU) until operator approval.
- Gemini platform: Enterprise AI Agents on GKE: - Defense-in-depth zero-trust governance: GKE Gateway + GCPAgentGateway + GCPAuthzPolicy, Pod **Agent Identity** SPIFFE credentials, **Auth Manager** 3-legged OAuth (S256 PKCE), live **Model Armor** prompt-injection blocking (INC-409), and 0-token snapshot hygiene audits.
- Gemini platform: Enterprise AI Agents on GKE: - Export secret-scrubbed W3C **OpenTelemetry** GenAI spans to **Cloud Trace** and score live triage sessions with a pure-Go **Gemini platform** autorater (make eval).
- Or work on the Gemini platform workshop: cd ../gemini-platform

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/agent-substrate-workshop/blob/main/README.md
- README SHA: b32c92e41a2bcb0e73bd591d4cb2435a91bac5db
- Manifests: Makefile, gemini-platform/Makefile, intro/Makefile, gemini-platform/app/go.mod, intro/app/go.mod
- Sampled source files: gemini-platform/app/cmd/agent/main.go, gemini-platform/app/cmd/evalrunner/main.go, gemini-platform/app/cmd/ledger-api/main.go, gemini-platform/app/cmd/ledger-verify/main.go
- Git tree state: captured
- Evidence fingerprint: 7a7584b8613e8264fc65db6323f2f968b60860c1d3cf69b577473da352ddbbbc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
