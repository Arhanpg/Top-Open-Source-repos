# google/apps_script_tools

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/apps_script_tools
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:26:29+00:00

## Project purpose

This is not an official Google product. It is not supported by the Dart team.

## Why this project is used

Tools for writing Apps Scripts in the Dart programming language

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Dart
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

- Usage: The most common use case is to watch the output file of a dart2js
- Usage: compilation and upload it as Google Apps script whenever it changes.
- Usage: This is accomplished with the main-script (aka apps_script_watch when
- Usage: enabled through pub global activate).
- Usage: In its simplest form it just needs two arguments: the input file and
- Usage: a Google Drive destination. Every time the input file changes (and also
- Usage: initially at startup) it converts the JS file into a valid
- Usage: Google Apps script (prefixing it with a necessary preamble) and then

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/apps_script_tools/blob/master/README.md
- README SHA: b6f5d4693c5ce29ce8ae005c6981b7f1fab3ef4d
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: fc80325b33d26be7674a0430a8ddbd6c06b96e2e32fa7e770023773af2ba7d09

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
