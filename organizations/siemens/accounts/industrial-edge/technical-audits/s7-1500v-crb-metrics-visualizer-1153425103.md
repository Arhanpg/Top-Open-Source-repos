# industrial-edge/s7-1500v-crb-metrics-visualizer

- Company: Siemens
- Account: industrial-edge
- Repository: https://github.com/industrial-edge/s7-1500v-crb-metrics-visualizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:58:17+00:00

## Project purpose

Monitoring and visualization tool for **SIMATIC S7-1500V (Virtual PLC)** Cyclic Retentive Backup (CRB) performance statistics.

## Why this project is used

S7-1500V cyclic retentive data (CRB) metrics monitoring and visualization tool

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/beorn7/perks, github.com/cespare/xxhash/v2, github.com/kr/text, github.com/munnerz/goautoneg, github.com/prometheus/client_model, github.com/prometheus/common, github.com/prometheus/procfs, go.yaml.in/yaml/v2, golang.org/x/sys, google.golang.org/protobuf
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/vplc_collector/main.go

## Setup and usage

- Installation: You can find detailed information about the following steps in the docs
- Installation: - Configure S7-1500V connections
- Quick Start: 1. **Clone and navigate to the project directory**
- Quick Start: 2. **Configure S7-1500V credentials**:
- Quick Start: cp cfg-data/secrets-example.json cfg-data/secrets.json
- Usage: After successful installation:
- Usage: 1. **Access Dashboard**: Navigate to http://localhost:3000 in your web browser
- Usage: 2. **Login**: Use default credentials (admin/admin)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/industrial-edge/s7-1500v-crb-metrics-visualizer/blob/main/README.md
- README SHA: 3dc8717c1699af94c29623d70ed86e98a40e9d5e
- Manifests: src/vplc_collector/Dockerfile, src/vplc_collector/go.mod
- Sampled source files: src/vplc_collector/main.go
- Git tree state: captured
- Evidence fingerprint: d215096ae70236afe315ccb1ebab734e62d507fba949a9f46548dc00c2f57c7d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
