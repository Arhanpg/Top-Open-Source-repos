# google-gemini/gemini-live-translate-livekit

- Company: Alphabet (Google)
- Account: google-gemini
- Repository: https://github.com/google-gemini/gemini-live-translate-livekit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T01:58:31+00:00

## Project purpose

Real-time broadcast translation powered by the Gemini Live API and LiveKit.

## Why this project is used

Real-time broadcast translation powered by the Gemini Live API and LiveKit.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, CSS, Dockerfile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @livekit/components-react, @livekit/components-styles, @livekit/rtc-node, @types/node, @types/react, @types/react-dom, @types/uuid, @types/ws, eslint, eslint-config-next, livekit-client, livekit-server-sdk, next, qrcode.react, react, react-dom, typescript, uuid, ws
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/app/api/auth/status/route.ts, src/app/api/sessions/[sessionId]/route.ts, src/app/api/sessions/route.ts, src/app/api/token/route.ts

## Setup and usage

- Usage: 1. Click **Create session** — you'll be taken to the broadcast page
- Usage: 2. Allow microphone access and start speaking
- Usage: 3. Share the QR code (or URL) with attendees
- Usage: 4. Attendees open the link, pick a language from the dropdown
- Usage: 5. The server spins up a Gemini Live API translation bridge for that language
- Usage: 6. Subsequent attendees requesting the same language share the existing bridge

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google-gemini/gemini-live-translate-livekit/blob/main/README.md
- README SHA: 1572154ae1241c913d18c4019eb102df15240fe0
- Manifests: Dockerfile, package.json
- Sampled source files: src/app/api/auth/status/route.ts, src/app/api/sessions/[sessionId]/route.ts, src/app/api/sessions/route.ts, src/app/api/token/route.ts
- Git tree state: captured
- Evidence fingerprint: ed1890753974d252d85f9c747ba789e3679956d410fdb58afcfe12bb44530bcf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
