# google-gemini/gemini-live-api-examples

- Company: Alphabet (Google)
- Account: google-gemini
- Repository: https://github.com/google-gemini/gemini-live-api-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-20T12:54:08+00:00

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

- Languages: JavaScript, TypeScript, HTML, Python, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @google/genai, @types/express, @types/node, aiohttp, dotenv, express, fastapi, google-genai, mic, python-dotenv, python-multipart, speaker, tsx, twilio, typescript, uvicorn, vite, websockets
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: command-line/python/main.py, gemini-live-ephemeral-tokens-webrtc/server.ts, gemini-live-ephemeral-tokens-websocket/server.py, gemini-live-genai-python-sdk/main.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Gen AI SDK Python example**: Connect to the legacy BidiGenerateContent Live API using the Python Gen AI SDK (google-genai) and a FastAPI WebSocket backend.
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Ephemeral tokens & raw WebSocket example**: Legacy raw BidiGenerateContentConstrained WebSocket protocol example with a vanilla JavaScript frontend and a Python token server.
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Command-line Python example**: Minimal command-line app that streams microphone audio to BidiGenerateContent using Python.
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Command-line Node.js example**: Minimal command-line app that streams microphone audio to BidiGenerateContent using Node.js (@google/genai >= 3.7.0).
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Command-line Translation Python example**: Command-line tool that streams a remote audio URL into Gemini 4 Live Translate (gemini-4-live-translate).
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): * **Broadcast Translation Web App (LiveKit)**: Production-ready multilingual broadcast app built with Next.js, LiveKit, and the Gemini Live API. *(Standalone repository)*
- Legacy BidiGenerateContent WebSocket Examples (Backwards Compatibility): > Install the Gemini Live API Dev skill for AI-assisted development with the Live API in your coding agents.

## Evidence and provenance

- README: https://github.com/google-gemini/gemini-live-api-examples/blob/main/README.md
- README SHA: ae7938cfb83aadde808b08a3808ac0b9bac890ad
- Manifests: gemini-live-ephemeral-tokens-webrtc/package.json, gemini-live-ephemeral-tokens-websocket/pyproject.toml, gemini-live-ephemeral-tokens-websocket/requirements.txt, gemini-live-genai-python-sdk/Dockerfile, gemini-live-genai-python-sdk/requirements.txt, command-line/node/package.json
- Sampled source files: command-line/python/main.py, gemini-live-ephemeral-tokens-webrtc/server.ts, gemini-live-ephemeral-tokens-websocket/server.py, gemini-live-genai-python-sdk/main.py
- Git tree state: captured
- Evidence fingerprint: 23586cd55a83586335b83352646171c77a5cda75da3c57e53afd1a2d989fab9b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
