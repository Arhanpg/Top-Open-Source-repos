# google/arc-jazzy-linter

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/arc-jazzy-linter
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:33:59+00:00

## Project purpose

Use jazzy to lint your Objective-C and Swift documentation with Phabricator's arc command line tool.

## Why this project is used

A jazzy linter for use with Phabricator's arc command line tool.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: __phutil_library_init__.php, __phutil_library_map__.php, lint/linter/JazzyLinter.php

## Setup and usage

- Installation: Jazzy 0.6.0 or higher is required.
- Installation: Verify your version by running:
- Project-specific installation: You can add this repository as a git submodule. Add a path to the submodule in your .arcconfig
- Project-specific installation: "load": ["path/to/jazzy-linter"]
- Global installation: arcanist can load modules from an absolute path. But it also searches for modules in a directory
- Global installation: up one level from itself.
- Global installation: You can clone this repository to the same directory where arcanist and libphutil are located.
- Global installation: In the end it will look like this:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/arc-jazzy-linter/blob/develop/README.md
- README SHA: 39ad46890f90e0cd1765439f788edb7ab08014b2
- Manifests: none
- Sampled source files: __phutil_library_init__.php, __phutil_library_map__.php, lint/linter/JazzyLinter.php
- Git tree state: captured
- Evidence fingerprint: 6daf5b766b77133af41c5bc46074b51647f714cf044cac63fe2fc023e551de51

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
