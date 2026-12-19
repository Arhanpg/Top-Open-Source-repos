# google/arc-proselint

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/arc-proselint
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:35:51+00:00

## Project purpose

prose-lint is a lint engine for use with Phabricator's arc command line tool. It uses the open source proselint tool.

## Why this project is used

A proselint linter for use with Phabricator's arc command line tool.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: __phutil_library_init__.php, __phutil_library_map__.php, lint/linter/ProseLinter.php

## Setup and usage

- Usage: Create a .arclint file in the root of your project and add the following content:
- Usage: "include": "(\\.(md)$)"
- Usage: Feel free to change the include/exclude regexes to suit your project's needs.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/arc-proselint/blob/develop/README.md
- README SHA: bcec088eb54407ff1ccbd5ed998ad70afd6cba3e
- Manifests: none
- Sampled source files: __phutil_library_init__.php, __phutil_library_map__.php, lint/linter/ProseLinter.php
- Git tree state: captured
- Evidence fingerprint: 32c361e74cdafc1fc58a3b887b8ee7e32eb4c4a5340322bbf82c921a5a276c63

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
