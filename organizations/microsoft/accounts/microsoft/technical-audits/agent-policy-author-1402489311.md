# microsoft/Agent-Policy-Author

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Agent-Policy-Author
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:25:12+00:00

## Project purpose

Agent Policy Author is an open-source, local CLI for authoring portable authorization policies for tool-using agents. It statically analyzes an application, inventories agent actions, drafts editable canonical policies, generates behavioral tests, records human review evidence, and compiles the reviewed policy to multiple enforcement targets.

## Why this project is used

Agent Policy Author is an open-source, local CLI for authoring portable authorization policies for tool-using agents. It statically analyzes an application, inventories agent actions, drafts editable canonical policies, generates behavioral tests, records human review evidence, and compiles the reviewed policy to multiple enforcement targets.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: jsonschema, pydantic, pyyaml, textual, tree-sitter, tree-sitter-typescript, tree-sitter-yaml, typer
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/policy_authoring/__main__.py, src/policy_authoring/cli.py, src/policy_authoring/__init__.py, src/policy_authoring/adapters/__init__.py

## Setup and usage

- Installation: Agent Policy Author supports Python 3.11 through 3.13.
- Run without a persistent installation: uvx --from "git+https://github.com/microsoft/Agent-Policy-Author.git"
- Quick start: The recommended workflow starts with workbench.
- Quick start: policy-author workbench C:\src\my-agent
- Quick start: On the first run, this creates C:\src\my-agent\.agent-policy, statically
- Quick start: discovers actions, drafts canonical policies and tests, runs the canonical test
- Quick start: suite, and opens a full-screen terminal workbench. The workbench is the primary
- Quick start: - select a policy by clicking it in the left navigator or using the keyboard;

## Limitations and caveats

- Security and governance boundaries: The product uses these boundaries:
- Security and governance boundaries: - source discovery is static, bounded, and non-executing;
- Security and governance boundaries: - YAML input uses safe loading followed by strict model validation;
- Security and governance boundaries: - generated artifact paths are resolved beneath configured roots;
- Security and governance boundaries: - context attributes declare whether their source is authenticated,
- Security and governance boundaries: resolver-provided, workflow-provided, model-provided, or untrusted;
- Security and governance boundaries: - policy generation begins in needs_review;
- Security and governance boundaries: - normal compilation requires current approval and test evidence;

## Evidence and provenance

- README: https://github.com/microsoft/Agent-Policy-Author/blob/main/README.md
- README SHA: 7a0e6bc6db71c8ba2158222103cdbb1882195d49
- Manifests: pyproject.toml, examples/incident-response-agent/pyproject.toml
- Sampled source files: src/policy_authoring/__main__.py, src/policy_authoring/cli.py, src/policy_authoring/__init__.py, src/policy_authoring/adapters/__init__.py
- Git tree state: captured
- Evidence fingerprint: 51089468fbaf9a2c8c9543ebb122c15bd436eecb9ae7ad7778e179f21e7e9d60

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
