# google/arc-regex-line-length-linter

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/arc-regex-line-length-linter
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:37:43+00:00

## Project purpose

regex-line-length is a linter for use with Phabricator's arc command line tool. This linter is able to identify lines that exceed a certain length while ignoring lines that match a list of regexes.

## Why this project is used

A configurable line length linter for use with Phabricator's arc command line tool.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PHP
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __phutil_library_init__.php, __phutil_library_map__.php, lint/linter/LineLengthLinter.php

## Setup and usage

- Usage: Create a .arclint file in the root of your project and add the following content:
- Usage: "type": "regex-line-length"
- Usage: Feel free to change the include/exclude regexes to suit your project's needs.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/arc-regex-line-length-linter/blob/develop/README.md
- README SHA: 5323cddaa7a59990f965385977c40373d0612404
- Manifests: none
- Sampled source files: __phutil_library_init__.php, __phutil_library_map__.php, lint/linter/LineLengthLinter.php
- Git tree state: captured
- Evidence fingerprint: 1af3bdb110288c16ef8b08b429d2015d292aec3b0d2b00576d149e952528e4b4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
