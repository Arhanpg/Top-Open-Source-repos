# google-gemini/gemini-live-api-examples

- Company: Alphabet (Google)
- Account: google-gemini
- Repository: https://github.com/google-gemini/gemini-live-api-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T13:27:48+00:00

## Project purpose

The Live API enables low-latency, real-time voice and video interactions with Gemini. It processes continuous streams of audio, video, or text to deliver immediate, human-like spoken responses, creating a natural conversational experience for your users.

## Why this project is used

Gemini Live provides multimodal realtime agent capabilities. Build voice agents that can process vision and text in realtime.

## Core features

- **Live Interactions & Native WebRTC**:: **Live Interactions & Native WebRTC**:
  - Evidence: README.md#Key features
- **Full-Duplex Audio-Visual Conversations**:: **Full-Duplex Audio-Visual Conversations**:
  - Evidence: README.md#Key features
- **Multilingual support**:: **Multilingual support**:
  - Evidence: README.md#Key features
- **Unified thinking**:: **Unified thinking**:
  - Evidence: README.md#Key features
- **Barge-in**:: **Barge-in**:
  - Evidence: README.md#Key features
- **Tool use**:: **Tool use**:
  - Evidence: README.md#Key features
- **Audio transcriptions**:: **Audio transcriptions**:
  - Evidence: README.md#Key features

## Technology stack

- Languages: JavaScript, TypeScript, HTML, Go, Python, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @google/genai, @types/express, @types/node, aiohttp, cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/compute/metadata, dotenv, express, github.com/cespare/xxhash/v2, github.com/felixge/httpsnoop, github.com/gen2brain/malgo, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/google/go-cmp, github.com/google/s2a-go, github.com/googleapis/enterprise-certificate-proxy, github.com/googleapis/gax-go/v2, github.com/gorilla/websocket, go.opentelemetry.io/auto/sdk, go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp, go.opentelemetry.io/otel, go.opentelemetry.io/otel/log, go.opentelemetry.io/otel/metric, go.opentelemetry.io/otel/trace, golang.org/x/crypto, golang.org/x/net, golang.org/x/sys, golang.org/x/text, google-genai, google.golang.org/api, google.golang.org/genai, google.golang.org/genproto/googleapis/rpc, google.golang.org/grpc, google.golang.org/protobuf, mic, python-dotenv, speaker, tsx, typescript, vite
- Build/package tools: Docker build configuration, Go module manifest, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: command-line/go/main.go, command-line/python/main.py, gemini-live-ephemeral-tokens-webrtc/server-go/main.go, gemini-live-ephemeral-tokens-webrtc/server.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Gen AI SDK example (Python & Go)**: Connect to the legacy BidiGenerateContent Live API using either the Python (google-genai + FastAPI) or Go (google.golang.org/genai + net/http) backend with a shared zero-build Vanilla JS frontend.
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Ephemeral tokens & raw WebSocket example**: Legacy raw BidiGenerateContentConstrained WebSocket protocol example with a vanilla JavaScript frontend and a Python token server.
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Command-line Python example**: Minimal command-line app that streams microphone audio to BidiGenerateContent using Python.
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Command-line Node.js example**: Minimal command-line app that streams microphone audio to BidiGenerateContent using Node.js (@google/genai >= 3.7.0).
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Command-line Go example**: Minimal command-line app that streams microphone audio to BidiGenerateContent using Go (google.golang.org/genai).
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Command-line Translation Python example**: Command-line tool that streams a remote audio URL into Gemini 4 Live Translate (gemini-4-live-translate).
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Broadcast Translation Web App (LiveKit)**: Production-ready multilingual broadcast app built with Next.js, LiveKit, and the Gemini Live API. *(Standalone repository)*
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): > Install the Gemini Live API Dev skill for AI-assisted development with the Live API in your coding agents.

## Evidence and provenance

- README: https://github.com/google-gemini/gemini-live-api-examples/blob/main/README.md
- README SHA: f9d7269ec73838903dacfc785c7f3fb90a474367
- Manifests: gemini-live-ephemeral-tokens-webrtc/package.json, gemini-live-ephemeral-tokens-websocket/pyproject.toml, gemini-live-ephemeral-tokens-websocket/requirements.txt, command-line/go/go.mod, command-line/node/package.json, gemini-live-ephemeral-tokens-webrtc/server-go/Dockerfile
- Sampled source files: command-line/go/main.go, command-line/python/main.py, gemini-live-ephemeral-tokens-webrtc/server-go/main.go, gemini-live-ephemeral-tokens-webrtc/server.ts
- Git tree state: captured
- Evidence fingerprint: 79ebcb3eb7fa2491e7daecbc58b38690eb1e39a837d47284a258411725edaf9a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
