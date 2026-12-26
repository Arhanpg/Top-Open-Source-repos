# GoogleCloudPlatform/cos-customizer

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cos-customizer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:57:15+00:00

## Project purpose

Note: This is not an official Google product.

## Why this project is used

Image customizer for Container-Optimized OS from Google.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Starlark, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cloud.google.com/go, cloud.google.com/go/storage, github.com/google/go-cmp, github.com/google/subcommands, golang.org/x/oauth2, golang.org/x/sys, google.golang.org/api
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cmd/cos_customizer/main.go, src/cmd/metadata_watcher/main.go, src/cmd/provisioner/main.go, src/cmd/cos_customizer/disable_auto_update.go

## Setup and usage

- Quick Start: The COS Customizer is intended to be run as a sequence of steps in a Google
- Quick Start: Cloud Build workflow. It is implemented and distributed as a Docker container.
- Quick Start: Each subcommand of the COS Customizer implements a Google Cloud Build build
- Quick Start: step. Two of these steps need to be present for every image build, and the rest
- Quick Start: of the steps are optional steps that can be used for customizing a COS image.
- Quick Start: The required build steps are the start-image-build and finish-image-build
- Quick Start: steps. The start-image-build step initializes local state for the image build,
- Quick Start: and the finish-image-build step performs the image building operation with

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cos-customizer/blob/master/README.md
- README SHA: dec7e4ec93cb88c783cf0b2c103f24de7ee80694
- Manifests: go.mod, testing/seal_oem_test/Dockerfile
- Sampled source files: src/cmd/cos_customizer/main.go, src/cmd/metadata_watcher/main.go, src/cmd/provisioner/main.go, src/cmd/cos_customizer/disable_auto_update.go
- Git tree state: captured
- Evidence fingerprint: 20f404b033883c6eec8f59af3fc2873f6fce1186092ab642c4804a9191138cc8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
