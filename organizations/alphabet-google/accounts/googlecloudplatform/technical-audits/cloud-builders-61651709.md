# GoogleCloudPlatform/cloud-builders

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-builders
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:26:53+00:00

## Project purpose

This repository contains source code for official builders used with the [Google Cloud Build API](https://cloud.google.com/cloud-build/docs/).

## Why this project is used

Builder images and examples commonly used for Google Cloud Build

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Shell, Dockerfile, C#, Java, BitBake, Slim, Starlark, HTML, JavaScript, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: crcmod
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gcs-fetcher/cmd/gcs-fetcher/main.go, gcs-fetcher/cmd/gcs-uploader/main.go, gke-deploy/doc/app/app.py, gke-deploy/doc-gen/main.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-builders/blob/master/README.md
- README SHA: 31a341613bf9467d5bdc0854c347a2d3d524d1e7
- Manifests: bazel/Dockerfile, curl/Dockerfile, dotnet/Dockerfile, gcloud/Dockerfile, gcloud/requirements.txt, gcs-fetcher/Dockerfile
- Sampled source files: gcs-fetcher/cmd/gcs-fetcher/main.go, gcs-fetcher/cmd/gcs-uploader/main.go, gke-deploy/doc/app/app.py, gke-deploy/doc-gen/main.go
- Git tree state: captured
- Evidence fingerprint: 91a5ebbe4e133f41404b5b83205f7682261068bc36935a83947f7d7243535471

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
