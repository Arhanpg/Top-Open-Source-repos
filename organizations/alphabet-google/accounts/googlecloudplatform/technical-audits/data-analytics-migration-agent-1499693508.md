# GoogleCloudPlatform/data-analytics-migration-agent

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/data-analytics-migration-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:41:31+00:00

## Project purpose

> **Note:** This plugin, its skills, and companion packages are in **Preview**.

## Why this project is used

> **Note:** This plugin, its skills, and companion packages are in **Preview**.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: absl-py, databricks-sdk, dbx-dumper, fsspec, gcsfs, google-api-core, google-cloud-secret-manager, immutabledict, pydantic, pyyaml
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/dbx_dumper/dbx_dumper/cli.py, packages/gcp_spark_utils/cli.py, hooks/session_start.sh, packages/dbx_dumper/dbx_dumper/__init__.py

## Setup and usage

- Installation: Install the full multi-harness plugin (all 21 skills and plugin hooks) into your
- Installation: coding agent, or install individual skills via npx skills add. For pinned
- Installation: release tags, commit SHAs, or internal mirrors across any harness below, see
- Installation: Pinning and mirroring external downloads.
- Installation: claude plugin marketplace add https://github.com/GoogleCloudPlatform/data-analytics-migration-agent
- Installation: claude plugin install data-analytics-migration-agent@data-analytics-migration-agent
- Installation: agy plugin install https://github.com/GoogleCloudPlatform/data-analytics-migration-agent
- Installation: Add the plugin repository URL in Cursor's plugin configuration:

## Limitations and caveats

- Security: Coding agents can execute commands and invoke cloud APIs on your behalf. Apply
- Security: the principle of least privilege:
- Security: service account impersonation
- Security: instead of broad end-user credentials where possible.
- Security: - Grant service accounts only the
- Security: - Restrict automated test execution to dedicated development environments.
- Security: To report a security vulnerability, follow the Security Policy
- Security: and submit a report through

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/data-analytics-migration-agent/blob/main/README.md
- README SHA: 4dc175289d78ac09ea80832336f5026dbb3b0888
- Manifests: packages/dbx_dumper/pyproject.toml, packages/gcp_dama_tools/pyproject.toml, packages/gcp_spark_utils/pyproject.toml, packages/gcp_spark_utils/setup.py
- Sampled source files: packages/dbx_dumper/dbx_dumper/cli.py, packages/gcp_spark_utils/cli.py, hooks/session_start.sh, packages/dbx_dumper/dbx_dumper/__init__.py
- Git tree state: captured
- Evidence fingerprint: bdf37d32c1988cafb77d24e91b6fb29820b5a4c514561680dba9fb2f931da137

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
