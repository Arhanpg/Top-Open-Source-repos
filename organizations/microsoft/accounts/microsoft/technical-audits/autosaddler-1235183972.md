# microsoft/AutoSaddler

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AutoSaddler
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:32:25+00:00

## Project purpose

**AutoSaddler automatically improves LLM-agent harnesses by diagnosing execution traces, applying structured updates to prompts, tools, and middleware, and selecting changes that generalize.**

## Why this project is used

**AutoSaddler automatically improves LLM-agent harnesses by diagnosing execution traces, applying structured updates to prompts, tools, and middleware, and selecting changes that generalize.**

## Core features

- **Full-harness optimization:** searches over prompts, tool definitions and implementations, middleware hooks, and agent-loop logic.: **Full-harness optimization:** searches over prompts, tool definitions and implementations, middleware hooks, and agent-loop logic.
  - Evidence: README.md#✨ Highlights
- **In-depth diagnosis:** deeply debugs execution traces and the harness codebase to identify root causes rather than relying on shallow reflection.: **In-depth diagnosis:** deeply debugs execution traces and the harness codebase to identify root causes rather than relying on shallow reflection.
  - Evidence: README.md#✨ Highlights
- **Structured intervention:** targets prompts, tools, and middleware through an explicit patch taxonomy and phased Capability-to-Steering schedule instead of unc: **Structured intervention:** targets prompts, tools, and middleware through an explicit patch taxonomy and phased Capability-to-Steering schedule instead of unconstrained editing.
  - Evidence: README.md#✨ Highlights
- **Generalization-aware selection:** validates updates beyond the motivating trajectories and uses reflection with an evolution DAG (EvoDAG) to retain broadly us: **Generalization-aware selection:** validates updates beyond the motivating trajectories and uses reflection with an evolution DAG (EvoDAG) to retain broadly useful lessons.
  - Evidence: README.md#✨ Highlights
- **Durable execution:** records append-only events, immutable provenance, resumable state, and content-addressed candidates.: **Durable execution:** records append-only events, immutable provenance, resumable state, and content-addressed candidates.
  - Evidence: README.md#✨ Highlights

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: claude-agent-sdk, cloudpickle, github-copilot-sdk, gitpython, jsonschema, litellm, pyyaml, tqdm
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/autosaddler/v1/adapters/meta_are_adapter/__main__.py, src/autosaddler/v1/proposer/autosaddler/cli.py, src/autosaddler/v2/cli.py, src/autosaddler/__init__.py

## Setup and usage

- 🛠️ Installation: AutoSaddler requires Python 3.12-3.14, uv, and Git.
- 🛠️ Installation: git clone https://github.com/microsoft/AutoSaddler.git
- 🛠️ Installation: Run Python commands in this repository through uv run.
- 🚀 Quick Start: Run the deterministic, credential-free V2 template to exercise the optimization engine, event store,
- 🚀 Quick Start: candidate evolution, and output projections:
- 🚀 Quick Start: uv run python -m autosaddler.v2.cli \
- 🚀 Quick Start: --config configs/v2/local_template.yaml \
- 🚀 Quick Start: --run-id local-template

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AutoSaddler/blob/main/README.md
- README SHA: 8b8303cd0c452fd8fd8e646492c955784cc496c8
- Manifests: pyproject.toml
- Sampled source files: src/autosaddler/v1/adapters/meta_are_adapter/__main__.py, src/autosaddler/v1/proposer/autosaddler/cli.py, src/autosaddler/v2/cli.py, src/autosaddler/__init__.py
- Git tree state: captured
- Evidence fingerprint: 0d172c812764f7f52443a9339c84a3fab35440e6847d4157b464e35a38029871

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
