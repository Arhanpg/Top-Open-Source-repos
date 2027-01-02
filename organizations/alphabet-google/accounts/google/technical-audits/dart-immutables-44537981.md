# google/dart-immutables

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/dart-immutables
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:38:23+00:00

## Project purpose

An experiment on wrapping arbitrary values to make them *recursively* immutable.

## Why this project is used

An experiment on wrapping arbitrary values to make them *recursively* immutable.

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

- Note on mirror usage: This library does not require any symbol to be preserved, but does need some
- Note on mirror usage: way to call getters / methods by symbol (not by name). This is currently done
- Note on mirror usage: with the smoke library, but since I
- Note on mirror usage: haven't written the required transformer yet the whole immutable library is just
- Note on mirror usage: disabled when compiling with dart2js.
- Usage: For instance, if you have a class Foo that you want to expose as immutable:
- Usage: import 'package:di/di.dart';
- Usage: import 'package:immutables/immutables.dart';

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/dart-immutables/blob/master/README.md
- README SHA: dc418d94bc90dcb81ff7f38f8e2584811886d543
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 91821855b4389c6c7ec3651d830729be3b17fb52646207112c36e5ebbeb5fe86

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
