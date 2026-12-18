# google/android-emulator-m1-preview

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/android-emulator-m1-preview
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:06:16+00:00

## Project purpose

Support for downloading the M1-based emulator was added to SDK Manager, so it's not necessary to go to the Github releases page to download a standalone .app anymore. In AVD Manager go to the Other Images tab as by default it doesn't show the ARM64 images.

## Why this project is used

Support for downloading the M1-based emulator was added to SDK Manager, so it's not necessary to go to the Github releases page to download a standalone .app anymore. In AVD Manager go to the Other Images tab as by default it doesn't show the ARM64 images.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Known issues: - Webview doesn't work in the AOSP version, but works in the Google APIs version preview v3. However, Chrome doesn't work.
- Known issues: - Video codecs not working
- Known issues: - 32 bit ARM apps won't work
- Known issues: - Graphical glitches in some Vulkan apps
- Known issues: - Popup on startup about not being able to find the ADB path (ADB will still notice the emulator if you have it installed though)
- Known issues: - When building, it may be faster to start then cancel the Python triggered build and then reissue ninja -C objs install/strip versus letting the Python triggered build finish.

## Evidence and provenance

- README: https://github.com/google/android-emulator-m1-preview/blob/main/README.markdown
- README SHA: 2599a2a52de4e7de0bec60676d924ed5b15576da
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 4d98bdc9d74d59e6788aebd1e987094a2b6d06af37f0f9c5c66209b32ef0ba85

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
