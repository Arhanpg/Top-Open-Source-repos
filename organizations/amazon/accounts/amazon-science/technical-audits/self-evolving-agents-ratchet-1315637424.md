# amazon-science/Self-Evolving-Agents-Ratchet

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/Self-Evolving-Agents-Ratchet
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T14:59:49+00:00

## Project purpose

Ratchet is a self-evolving single-agent system that turns its own failures into a governed library of natural-language skills, so a frozen LLM keeps improving on code and patch benchmarks without weight updates. It is the reference implementation of Ratchet: A Minimal Hygiene Recipe for Self-Evolving LLM Agents, whose contribution is the library's lifecycle discipline: skills are synthesised from clustered failures, injected as prompt guidance, and retired once they stop helping, under a bound that keeps the library from drifting.

## Why this project is used

Reference implementation of Ratchet: a minimal hygiene recipe for self-evolving LLM agents (arXiv:2605.22148)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pydantic, pyyaml
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: skillevo/cli/main.py, skillevo/core/__init__.py, skillevo/core/config.py, skillevo/core/constants.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/Self-Evolving-Agents-Ratchet/blob/main/README.md
- README SHA: bf708370feaf93052f45c30a4fdab05d9abc8b1c
- Manifests: pyproject.toml
- Sampled source files: skillevo/cli/main.py, skillevo/core/__init__.py, skillevo/core/config.py, skillevo/core/constants.py
- Git tree state: captured
- Evidence fingerprint: 976a39ed6a1862d7ec4eec18689c4965d110e18ea533cf087037a72df6003991

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
