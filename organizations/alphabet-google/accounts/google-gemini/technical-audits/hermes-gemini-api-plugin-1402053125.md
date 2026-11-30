# google-gemini/hermes-gemini-api-plugin

- Company: Alphabet (Google)
- Account: google-gemini
- Repository: https://github.com/google-gemini/hermes-gemini-api-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T15:54:23+00:00

## Project purpose

Native Google AI Studio Gemini (**Nano Banana**) image generation and editing backend plugin for Hermes Agent.

## Why this project is used

Native Google AI Studio Gemini (**Nano Banana**) image generation and editing backend plugin for Hermes Agent.

## Core features

- **Multi-reference image editing**: Pass image_url and/or reference_image_urls (up to 14 reference images across HTTP(S) URLs, data: URIs, or local file paths) t: **Multi-reference image editing**: Pass image_url and/or reference_image_urls (up to 14 reference images across HTTP(S) URLs, data: URIs, or local file paths) to edit, restyle, or combine images.
  - Evidence: README.md#Features
- **Safety & size guards**: Uses Hermes's SSRF-safe HTTP client for remote URLs, blocks local credential store reads via raise_if_read_blocked, sniffs magic bytes: **Safety & size guards**: Uses Hermes's SSRF-safe HTTP client for remote URLs, blocks local credential store reads via raise_if_read_blocked, sniffs magic bytes (PNG, JPEG, WebP, GIF) before upload, and enforces a 25 MB per-image cap plus an 80 MB total inline payload ceiling.
  - Evidence: README.md#Features
- **Session token accounting**: Reports promptTokenCount, candidatesTokenCount, thoughtsTokenCount, and cachedContentTokenCount to Hermes's record_token_usage.: **Session token accounting**: Reports promptTokenCount, candidatesTokenCount, thoughtsTokenCount, and cachedContentTokenCount to Hermes's record_token_usage.
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __init__.py

## Setup and usage

- Installation: Install from the Hermes Plugin Catalog:
- Installation: hermes plugins install gemini-image
- Installation: Or install directly from GitHub:
- Installation: hermes plugins install https://github.com/google-gemini/hermes-gemini-api-plugin

## Limitations and caveats

- Security & Privacy Disclosure: - **External network calls**: Sends text prompts and optional inline reference images over HTTPS to https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent (or a custom image_gen.gemini.base_url) authenticated via GEMINI_API_KEY. Remote http(s):// reference image URLs passed to image_generate are fetched through Hermes's SSR
- Security & Privacy Disclosure: - **Filesystem access**: Reads local reference image paths explicitly passed by the caller (guarded by agent.file_safety.raise_if_read_blocked) and writes generated output images to $HERMES_HOME/cache/generated/images/.
- Security & Privacy Disclosure: - **No background processes or telemetry**: Spawns no shell commands or background workers and collects no telemetry.

## Evidence and provenance

- README: https://github.com/google-gemini/hermes-gemini-api-plugin/blob/main/README.md
- README SHA: bcc0d6c1a286d673dd6d76e3880769ececc200af
- Manifests: none
- Sampled source files: __init__.py
- Git tree state: captured
- Evidence fingerprint: b418ce8efa4a02a7679914d74be03f348bc0a2f1775b180297dbe0dd3f755993

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
