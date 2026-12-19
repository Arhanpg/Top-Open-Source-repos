# GoogleCloudPlatform/clickhouse-in-gce

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/clickhouse-in-gce
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:20:21+00:00

## Project purpose

This repository holds the terraform manifest file and necessary script files to deploy a clickhouse cluster using Compute Engine virtual machines.

## Why this project is used

This repository holds the terraform manifest file and necessary script files to deploy a clickhouse cluster using Compute Engine virtual machines.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Shell, Lua
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: terraform/clickhouse/scripts/clickhouse-config-cluster.py, terraform/clickhouse/scripts/clickhouse-start-up-script.sh, terraform/clickhouse/scripts/createtable.py, terraform/clickhouse/scripts/grafana-install.sh

## Setup and usage

- Quick start: Set the project_id variable: in the terraform directory, create
- Quick start: a file terraform.tfvar with the following as content:
- Quick start: project_id = "your_gcp_project_id"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/clickhouse-in-gce/blob/main/README.md
- README SHA: c3eef8f101ecac0b6cbd52617ef8cb9110d80e4a
- Manifests: none
- Sampled source files: terraform/clickhouse/scripts/clickhouse-config-cluster.py, terraform/clickhouse/scripts/clickhouse-start-up-script.sh, terraform/clickhouse/scripts/createtable.py, terraform/clickhouse/scripts/grafana-install.sh
- Git tree state: captured
- Evidence fingerprint: 801ac8e38cc71f10722b8829c654712e71ce3ba48d1e799621310152335fa76c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
