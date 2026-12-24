# google/bis-applayer-audio-metadata-auth-nrf5340

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/bis-applayer-audio-metadata-auth-nrf5340
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:45:55+00:00

## Project purpose

A prototype of **ABISA** (App-layer authentication of BIS Audio) for Bluetooth LE Audio Broadcast Isochronous Streams (BIS), built for the Nordic nRF5340 DK alongside a portable C core, host simulator, and browser oscilloscope. ABISA protects a BIS stream by publishing signed short hashes of consecutive audio windows in Periodic Advertising (docs/protocol.md).

## Why this project is used

A prototype of **ABISA** (App-layer authentication of BIS Audio) for Bluetooth LE Audio Broadcast Isochronous Streams (BIS), built for the Nordic nRF5340 DK alongside a portable C core, host simulator, and browser oscilloscope. ABISA protects a BIS stream by publishing signed short hashes of consecutive audio windows in Periodic Advertising (docs/protocol.md).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Python, JavaScript, CMake, Shell, HTML, CSS, PowerShell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: apps/assistant/src/main.c, apps/broadcaster/src/main.c, apps/earbud/src/main.c, tools/scope/app.js

## Setup and usage

No setup information established.

## Limitations and caveats

- Protocol limitations: These follow from the protocol itself; the assistant reports them as "can't verify":
- Protocol limitations: - **Hash off looks like the placeholder attack (v1 only).** Swapping in the placeholder, stripping
- Protocol limitations: the ABISA AD, or rewriting the version looks the same as a broadcaster with hashing off. On a v1
- Protocol limitations: stream the assistant reports the stream as unprotected or unsupported and keeps the gate open; on
- Protocol limitations: a v2 stream the 1 s coverage credit drains and mutes the gate (why=credit).
- Protocol limitations: - **Overshadowing the PA.** Placeholders and PA reports without ABISA aren't authenticated. On a v1
- Protocol limitations: stream overshadowing makes everything "can't verify"; on a v2 stream it drains coverage credit and
- Protocol limitations: mutes within about 1 s.

## Evidence and provenance

- README: https://github.com/google/bis-applayer-audio-metadata-auth-nrf5340/blob/main/README.md
- README SHA: ce18876eb61d2d561f3b900d54c999395c052fd9
- Manifests: tests/CMakeLists.txt, apps/assistant/CMakeLists.txt, apps/broadcaster/CMakeLists.txt, apps/earbud/CMakeLists.txt, tests/zephyr/asst_gate/CMakeLists.txt, tests/zephyr/asst_pipe/CMakeLists.txt
- Sampled source files: apps/assistant/src/main.c, apps/broadcaster/src/main.c, apps/earbud/src/main.c, tools/scope/app.js
- Git tree state: captured
- Evidence fingerprint: 94b868ef64159476897b74608803cad1ee08cb53d485d26562c160bad4c0a03c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
