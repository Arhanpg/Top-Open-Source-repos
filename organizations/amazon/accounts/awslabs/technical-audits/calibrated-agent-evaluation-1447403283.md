# awslabs/calibrated-agent-evaluation

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/calibrated-agent-evaluation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:52:11+00:00

## Project purpose

---

## Why this project is used

Calibrated, statistically honest evaluation of AI agents from their traces.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, JavaScript, Just, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: pydantic
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/calibrated_agent_evaluation/__main__.py, src/calibrated_agent_evaluation/review/app.py, src/calibrated_agent_evaluation/__init__.py, src/calibrated_agent_evaluation/_conversation.py

## Setup and usage

- Quickstart: The bundled sample corpus runs end to end in a temporary directory, with no keys or network:
- Quickstart: $ calibrated-agent-evaluation quickstart
- Quickstart: Seeded 6 agent traces + 9 gold labels into an offline local store
- Quickstart: First-pass result: 5 of 6 traces have a labeled failure.
- Quickstart: - trusted_broken_policy_tool: 2
- Quickstart: - dropped_material_fact: 1
- Quickstart: - vacancy_threshold_margin_mishandled: 1
- Quickstart: calibrated-agent-evaluation quickstart --certify goes further. It seeds 848 traces and writes a

## Limitations and caveats

- Security: See CONTRIBUTING for how to report a security
- Security: issue, and SECURITY.md for the security policy and the security model.

## Evidence and provenance

- README: https://github.com/awslabs/calibrated-agent-evaluation/blob/main/README.md
- README SHA: 30c97be1b067411b3465afe8f8ada24095a303c2
- Manifests: pyproject.toml
- Sampled source files: src/calibrated_agent_evaluation/__main__.py, src/calibrated_agent_evaluation/review/app.py, src/calibrated_agent_evaluation/__init__.py, src/calibrated_agent_evaluation/_conversation.py
- Git tree state: captured
- Evidence fingerprint: c1a83a1a06d922d2a9809fc05731f9fdf39c06c7c43cac495140b61e213beb12

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
