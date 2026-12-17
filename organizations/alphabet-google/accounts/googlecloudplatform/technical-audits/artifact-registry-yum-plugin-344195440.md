# GoogleCloudPlatform/artifact-registry-yum-plugin

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/artifact-registry-yum-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:30:22+00:00

## Project purpose

This repository contains plugins for the YUM and DNF package tools which add support for accessing authenticated Artifact Registry repositories.

## Why this project is used

This repository contains plugins for the YUM and DNF package tools which add support for accessing authenticated Artifact Registry repositories.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Go
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/ar-token/main.go, dnf/artifact-registry.py, yum/artifact-registry.py

## Setup and usage

- Configuration and usage: These plugins enable authenticated access to
- Configuration and usage: repositories. After installing the appropriate yum
- Configuration and usage: or dnf plugin, add the definition for your
- Configuration and usage: repository following the
- Configuration and usage: official instructions.
- Configuration and usage: By default, the plugin will attempt to detect and
- Configuration and usage: use application default credentials as documented
- Configuration and usage: Practically this usually means using the

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/artifact-registry-yum-plugin/blob/main/README.md
- README SHA: fea84e1cc8770b5b331c56f4bfda4ffb4cab34d4
- Manifests: go.mod
- Sampled source files: cmd/ar-token/main.go, dnf/artifact-registry.py, yum/artifact-registry.py
- Git tree state: captured
- Evidence fingerprint: 5a65cade5502b43d6016e64f74d5476865a7ffe0ece2c512d9255f32f86f45e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
