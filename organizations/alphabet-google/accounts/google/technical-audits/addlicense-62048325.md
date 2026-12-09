# google/addlicense

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/addlicense
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:29:52+00:00

## Project purpose

The program ensures source code files have copyright license headers by scanning directory patterns recursively.

## Why this project is used

A program which ensures source code files have copyright license headers by scanning directory patterns recursively

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/bmatcuk/doublestar/v4, golang.org/x/sync
- Build/package tools: Docker build configuration, Bundler manifest, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, main_test.go, testdata/expected/file.c, testdata/expected/file.cc

## Setup and usage

- usage: addlicense [flags] pattern [pattern ...]
- usage: -c copyright holder (default "Google LLC")
- usage: -check check only mode: verify presence of license headers and exit with non-zero code if missing
- usage: -ignore file patterns to ignore, for example: -ignore **/*.go -ignore vendor/**
- usage: -l license type: apache, bsd, mit, mpl (default "apache")
- usage: -s Include SPDX identifier in license header. Set -s=only to only include SPDX identifier.
- usage: -v verbose mode: print the name of the files that are modified
- usage: -y copyright year(s) (default is the current year)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/addlicense/blob/master/README.md
- README SHA: c74ccbf02ae3546ebed15014068c7f864a98fb2e
- Manifests: Dockerfile, go.mod, testdata/expected/Gemfile, testdata/initial/Gemfile
- Sampled source files: main.go, main_test.go, testdata/expected/file.c, testdata/expected/file.cc
- Git tree state: captured
- Evidence fingerprint: 8f2f0c11f2e41b48f4380876232ee791b47b6219801d6ec40a6873408c926751

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
