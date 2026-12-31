# awslabs/cross-app-local-ai

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/cross-app-local-ai
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T10:05:45+00:00

## Project purpose

A native macOS menu bar application that brings AI-powered text generation, speech-to-text (STT), and text-to-speech (TTS) to any application on your Mac. Using global hotkeys and a floating overlay, it captures text from whichever app you're working in, refines or explains it via an LLM, and inserts the result back — all without leaving your current context.

## Why this project is used

A native macOS menu bar application that brings AI-powered text generation, speech-to-text (STT), and text-to-speech (TTS) to any application on your Mac. Using global hotkeys and a floating overlay, it captures text from whichever app you're working in, refines or explains it via an LLM, and inserts the result back — all without leaving your current context.

## Core features

- **Text Refinement (LLM)** — select text in any app, press a hotkey, and get a context-aware rewrite. Per-application system prompt templates (Slack, Outlook, Gm: **Text Refinement (LLM)** — select text in any app, press a hotkey, and get a context-aware rewrite. Per-application system prompt templates (Slack, Outlook, Gmail, VS Code, Word, and more), streaming generation, iterative refinement, an explain mode, quick-prompt shortcuts, and per-app adaptive learning of your writing preferences.
  - Evidence: README.md#Features
- **Voice Input (STT)** — push-to-talk dictation powered by WhisperKit, running on the Apple Neural Engine. Multiple model tiers (75 MB to 3.1 GB), 39 supported l: **Voice Input (STT)** — push-to-talk dictation powered by WhisperKit, running on the Apple Neural Engine. Multiple model tiers (75 MB to 3.1 GB), 39 supported languages, configurable input device.
  - Evidence: README.md#Features
- **Read Aloud (TTS)** — on-device neural text-to-speech (Kokoro-82M via CoreML) with word-level highlighting synchronized to playback, adjustable speed, and an o: **Read Aloud (TTS)** — on-device neural text-to-speech (Kokoro-82M via CoreML) with word-level highlighting synchronized to playback, adjustable speed, and an optional LLM-powered summarize action for long selections. Falls back to the system AVSpeechSynthesizer when the neural model isn't available yet.
  - Evidence: README.md#Features
- **Flexible model execution** — the same interface works whether inference happens locally via llama.cpp with Metal acceleration, or in the cloud via Amazon Bedr: **Flexible model execution** — the same interface works whether inference happens locally via llama.cpp with Metal acceleration, or in the cloud via Amazon Bedrock (Claude, Amazon Nova), using your existing AWS credential chain.
  - Evidence: README.md#Features
- **Model integrity verification** — all model downloads are verified with streaming SHA-256 hashing and automatically re-downloaded on mismatch.: **Model integrity verification** — all model downloads are verified with streaming SHA-256 hashing and automatically re-downloaded on mismatch.
  - Evidence: README.md#Features
- **Privacy-respecting telemetry** — anonymous, opt-out, daily-aggregate-only usage counts. The telemetry system is a no-op in builds without configured credentia: **Privacy-respecting telemetry** — anonymous, opt-out, daily-aggregate-only usage counts. The telemetry system is a no-op in builds without configured credentials, which is the default for anyone building from this source.
  - Evidence: README.md#Features

## Technology stack

- Languages: Swift, Shell, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Sources/App/AppPreferences.swift, Sources/App/AppResolver.swift, Sources/App/AppState+Pipelines.swift, Sources/App/AppState+ReadAloud.swift

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See SECURITY.md for documented security considerations and accepted risks, including the XPC credential helper design, SPM supply chain posture, and Accessibility permission scope. If you discover a potential security issue, please follow the instructions there rather than opening a public issue.

## Evidence and provenance

- README: https://github.com/awslabs/cross-app-local-ai/blob/main/README.md
- README SHA: 809bc5eb63db86cf7d9f2aee5c612fe61d98819e
- Manifests: Makefile
- Sampled source files: Sources/App/AppPreferences.swift, Sources/App/AppResolver.swift, Sources/App/AppState+Pipelines.swift, Sources/App/AppState+ReadAloud.swift
- Git tree state: captured
- Evidence fingerprint: 485944b5c9cfc8c6d4519fef00b7a165dfb77bce8f4a214f3af851f7d990e45e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
