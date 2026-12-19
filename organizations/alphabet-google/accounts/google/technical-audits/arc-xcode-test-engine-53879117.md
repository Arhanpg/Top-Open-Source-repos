# google/arc-xcode-test-engine

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/arc-xcode-test-engine
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T14:25:34+00:00

## Project purpose

xcode-test-engine is a test engine for use with Phabricator's arc command line tool.

## Why this project is used

An Xcode test engine for use with Phabricator's arc command line tool.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: __phutil_library_init__.php, __phutil_library_map__.php, engine/XcodeUnitTestEngine.php, parser/XcodeTestResultParser.php

## Setup and usage

- Usage: Create a .arcunit file in the root of your project and add the following content:
- Usage: "type": "xcode-test-engine",
- Usage: "include": "(\\.(m|h|mm|swift)$)",
- Usage: "exclude": "(/Pods/)"
- Usage: Feel free to change the include/exclude regexes to suit your project's needs.
- Usage: Now modify your .arcconfig file by adding the following configuration:
- Usage: "workspace": "path/to/Workspace.xcworkspace",
- Usage: "scheme": "UnitTestsScheme",

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/arc-xcode-test-engine/blob/develop/README.md
- README SHA: b1edfd8d2bc146697ec16c07dd617ef21ab67481
- Manifests: none
- Sampled source files: __phutil_library_init__.php, __phutil_library_map__.php, engine/XcodeUnitTestEngine.php, parser/XcodeTestResultParser.php
- Git tree state: captured
- Evidence fingerprint: 84aaa58018f05700c2c6061ee6eee63ace54161cbb2bb2f21594ee33f4fd5a09

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
