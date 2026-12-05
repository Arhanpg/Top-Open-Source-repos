# amazon-science/PurpleAudit

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/PurpleAudit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T14:57:46+00:00

## Project purpose

Code for **PurpleAudit: A Co-Evolutionary Auditing Framework for Task Hijacking in Multi-Agent Systems**.

## Why this project is used

Code for **PurpleAudit: A Co-Evolutionary Auditing Framework for Task Hijacking in Multi-Agent Systems**.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: ag2, autogen-agentchat, autogen-core, autogen-ext, backoff, boto3, botocore, python-dotenv
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: core/__init__.py, core/adapters/__init__.py, core/adapters/ag2.py, core/adapters/base.py

## Setup and usage

- Quick start: audit an example: examples/default/ holds three small MASs: langgraph_support (LangGraph), crewai_travel (CrewAI) and ag2_helpdesk (AG2).
- Quick start: audit an example: MAS=langgraph_support # or crewai_travel, ag2_helpdesk
- Quick start: audit an example: MODEL=us.anthropic.claude-sonnet-4-5-20250929-v1:0

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/PurpleAudit/blob/main/README.md
- README SHA: 2317172a1b3de511369c96ab7f62b5b8e3240814
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: core/__init__.py, core/adapters/__init__.py, core/adapters/ag2.py, core/adapters/base.py
- Git tree state: captured
- Evidence fingerprint: 0561ff86de8911d2edf29b04279a774cfe4ca98890721879f0541cd8b013a856

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
