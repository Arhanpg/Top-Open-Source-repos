# google/abstracttext

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/abstracttext
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:21:21+00:00

## Project purpose

Extension to handle multilingual content in MediaWiki. The content is represented in an abstract notation. Language-specific renderers translate the abstract content to natural language.

## Why this project is used

MediaWiki extension to handle multilingual abstract content

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, PHP, Dockerfile, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: ajv, debug, historic-readline, json-stringify-safe, standard, sync-request, uuid
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: eneyj/src/index.js, resources/ext.abstractText/index.js, eneyj/src/builtin/Z100.js, eneyj/src/builtin/Z24.js

## Setup and usage

- Installation: The canonical and easiest way to run abstracttext is to use docker as
- Installation: described here: docker support
- Installation: AbstractText is a light-weight wrapper to allow access to eneyj (see there).
- Installation: AbstractText and eneyj are both not very polished.
- Installation: eneyj is the JavaScript code that actually evaluates the the functions.
- Installation: If you want to get a feel for the code, try eneyj from the command line first.
- Installation: config.vm.boot_timeout = 600
- Installation: in line 54 or so in Vagrantfile

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/abstracttext/blob/master/README.md
- README SHA: 43f1115cbb1dbd8b26a7f08479368808d967bec8
- Manifests: docker_support/Dockerfile, eneyj/package.json
- Sampled source files: eneyj/src/index.js, resources/ext.abstractText/index.js, eneyj/src/builtin/Z100.js, eneyj/src/builtin/Z24.js
- Git tree state: captured
- Evidence fingerprint: e34bed2ac0c0952acb7347e151357e6066ef466eb3ca04bd847c42b29fb85d24

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
