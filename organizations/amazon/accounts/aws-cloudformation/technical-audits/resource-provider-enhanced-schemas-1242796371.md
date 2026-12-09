# aws-cloudformation/resource-provider-enhanced-schemas

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/resource-provider-enhanced-schemas
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:53:24+00:00

## Project purpose

Enhanced AWS CloudFormation resource provider schemas with additional validation constraints extracted from AWS APIs, Smithy models, and expert knowledge.

## Why this project is used

Enhanced AWS CloudFormation resource provider schemas with additional validation constraints extracted from AWS APIs, Smithy models, and expert knowledge.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: regex, requests
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cfn_schemas/cli.py, src/cfn_schemas/__init__.py, src/cfn_schemas/assembly.py, src/cfn_schemas/audit.py

## Setup and usage

- Usage: Download the latest schemas from the latest release:
- Usage: - **schemas-cfn-lint.zip** — Content-addressed schemas with per-region mappings and custom validation keywords
- Usage: - **schemas-standard.zip** — Flat per-resource-type schemas with standard JSON Schema keywords
- Usage: - **patches.zip** — Raw human-authored patch overlays (custom validation keywords)
- Usage: - **patches-standard.zip** — Patch overlays with custom keywords translated to standard JSON Schema, for consumers that overlay patches onto a base schema but only support Draft-7

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/resource-provider-enhanced-schemas/blob/main/README.md
- README SHA: 24b9b553f52bd8a57f25639f3a1c35b0084ea6a9
- Manifests: pyproject.toml
- Sampled source files: src/cfn_schemas/cli.py, src/cfn_schemas/__init__.py, src/cfn_schemas/assembly.py, src/cfn_schemas/audit.py
- Git tree state: captured
- Evidence fingerprint: 0840bcdce1e6dfc118a0d858be42ff8a409a6d620553825c254d4b6e18ad4a5a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
