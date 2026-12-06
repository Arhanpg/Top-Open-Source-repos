# amazon-science/Self-Evolving-Agents-Double-Ratchet

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/Self-Evolving-Agents-Double-Ratchet
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T14:53:00+00:00

## Project purpose

Double Ratchet co-evolves an inspectable evaluation metric with a lifecycle-managed skill library, so a self-improving LLM agent can be trained on tasks where no reliable metric exists to grade it. It is the reference implementation of Who Grades the Grader? Co-Evolving Evaluation Metrics and Skills for Self-Improving LLM Agents: the metric loop (evalratchet/) evolves a pool of drawback detectors and the expression that combines them, while the skill loop (vendor/skillevo/) evolves the agent's natural-language skills, both driven by a frozen LLM with no weight updates.

## Why this project is used

Reference implementation of Double Ratchet: co-evolving an inspectable evaluation metric with a lifecycle-managed skill library for self-improving LLM agents (arXiv:2607.12790)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: evalratchet/core/__init__.py, evalratchet/core/types.py, config/__init__.py, config/config.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/Self-Evolving-Agents-Double-Ratchet/blob/main/README.md
- README SHA: 4f6a9bf3f2eec48799cc8887969b3d8d05d00c89
- Manifests: none
- Sampled source files: evalratchet/core/__init__.py, evalratchet/core/types.py, config/__init__.py, config/config.py
- Git tree state: captured
- Evidence fingerprint: 3a6edce32b612a7f3ed1a6e98bf8f3d04bed40622f3a39fa29842f0586dafb07

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
