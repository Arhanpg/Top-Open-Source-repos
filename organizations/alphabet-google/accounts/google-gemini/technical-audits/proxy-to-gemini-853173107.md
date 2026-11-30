# google-gemini/proxy-to-gemini

- Company: Alphabet (Google)
- Account: google-gemini
- Repository: https://github.com/google-gemini/proxy-to-gemini
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:15:30+00:00

## Project purpose

> [!IMPORTANT] > Gemini API officially supports OpenAI API compatibility and this sidecar is no longer needed. > See the blog post for more details!

## Why this project is used

A proxy sidecar to access Gemini models via OpenAI and Ollama APIs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/ai, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/longrunning, github.com/felixge/httpsnoop, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/golang/groupcache, github.com/golang/protobuf, github.com/google/generative-ai-go, github.com/google/s2a-go, github.com/google/uuid, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/gorilla/mux, go.opencensus.io, go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/oauth2, golang.org/x/sync, golang.org/x/sys, golang.org/x/text, golang.org/x/time, google.golang.org/api, google.golang.org/genproto/googleapis/api, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/proxy-to-gemini/main.go, internal/internal.go, ollama/ollama.go, openai/chat.go

## Setup and usage

- Usage with OpenAI API: $ docker run -p 5555:5555 -e GEMINI_API_KEY=$GEMINI_API_KEY googlegemini/proxy-to-gemini
- Usage with OpenAI API: 2024/07/20 19:35:21 Starting server on :5555
- Usage with OpenAI API: Once server starts, you can access Gemini models through the proxy server
- Usage with OpenAI API: by using OpenAI API and client libraries.
- Usage with OpenAI API: $ curl http://127.0.0.1:5555/v1/chat/completions \
- Usage with OpenAI API: -H "Content-Type: application/json" \
- Usage with OpenAI API: "model": "gemini-1.5-pro",
- Usage with OpenAI API: "messages": [{"role": "user", "content": "Hello, world!"}]

## Limitations and caveats

- Known OpenAI Limitations: * Only chat completions and embeddings are planned to be supported.
- Known OpenAI Limitations: * Tool support is work in progress.
- Known OpenAI Limitations: * Only text input and output is supported for now.
- Known OpenAI Limitations: * response_format is not supported yet.
- Known Ollama Limitations: * Streaming is not yet supported.
- Known Ollama Limitations: * Images are not supported.
- Known Ollama Limitations: * Response format is not supported.
- Known Ollama Limitations: * Model parameters not supported by Gemini are ignored.

## Evidence and provenance

- README: https://github.com/google-gemini/proxy-to-gemini/blob/main/README.md
- README SHA: 43e380d36f10320c69a344c3ce66f6935b9df6db
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/proxy-to-gemini/main.go, internal/internal.go, ollama/ollama.go, openai/chat.go
- Git tree state: captured
- Evidence fingerprint: 80bcc560c1222a1c9c3116ddd4ad068d85acbe10943621ccfb6eb20c0845be82

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
