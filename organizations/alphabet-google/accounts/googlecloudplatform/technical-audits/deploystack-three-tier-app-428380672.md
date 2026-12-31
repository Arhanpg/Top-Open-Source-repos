# GoogleCloudPlatform/deploystack-three-tier-app

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/deploystack-three-tier-app
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:41:30+00:00

## Project purpose

This is a simple todo application written in containers that uses a MySQL backend along with Redis Caching to drive a API and a frontend that powers a simple little Todo application. It also spins up Google Cloud infrastructure to power the application.

## Why this project is used

This is a simple todo application written in containers that uses a MySQL backend along with Redis Caching to drive a API and a frontend that powers a simple little Todo application. It also spins up Google Cloud infrastructure to power the application.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, HCL, JavaScript, Shell, Dockerfile, HTML, CSS, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/go-sql-driver/mysql, github.com/gomodule/redigo, github.com/gorilla/handlers, github.com/gorilla/mux
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: code/middleware/main.go, .deploystack/scripts/postinstall.sh, code/database/load_schema.sh, code/frontend/massage.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/deploystack-three-tier-app/blob/main/README.md
- README SHA: 3b518de7bd36d15404f6de4b5f8b0d83d5db2578
- Manifests: code/Makefile, code/database/Dockerfile, code/frontend/Dockerfile, code/middleware/Dockerfile, code/middleware/go.mod
- Sampled source files: code/middleware/main.go, .deploystack/scripts/postinstall.sh, code/database/load_schema.sh, code/frontend/massage.sh
- Git tree state: captured
- Evidence fingerprint: f113361528eb035a5e286a1095632f61c4ef715321260b7d269fa65ad3c23f16

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
