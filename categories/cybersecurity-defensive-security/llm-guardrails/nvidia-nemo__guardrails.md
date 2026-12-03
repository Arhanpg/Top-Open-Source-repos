---
repository: NVIDIA/NeMo-Guardrails
url: https://github.com/NVIDIA-NeMo/Guardrails
category: cybersecurity-defensive-security
subcategory: llm-guardrails
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, Apache-2.0 LICENSE and migration notice inspected
---

# NVIDIA/NeMo-Guardrails

**GitHub:** [https://github.com/NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails)  
**Category:** Cybersecurity and defensive security / LLM application guardrails  
**Default branch:** `develop`  
**Audit status:** Manual static review of the programmable guardrails model, Python package metadata and API migration notice. No guardrail policy, LLM target or tool-call flow was executed.

## Technology stack

- **Language/runtime:** Python 3.11–3.13 in the inspected package manifest; package `nemoguardrails` version 0.25.0.
- **Core libraries:** Pydantic, JSON Schema, Jinja2, Lark, ONNX Runtime, FastEmbed, aiohttp, NumPy and Typer.
- **Optional integrations:** FastAPI/Uvicorn server, OpenAI API, OpenTelemetry, Presidio PII detection, YARA, Google Cloud Language, multilingual detection and evaluation UI.
- **Policy authoring:** Colang and declarative/configuration-driven guardrails, with local rule checks and model-backed checks.
- **License:** Apache-2.0.

## Core features

- Applies programmable safety/security controls to LLM and agent applications.
- Supports input/output checks, dialog-flow constraints, retrieval/RAG checks and controls around tool execution.
- Provides checks for jailbreaks, prompt injection and unsafe tool calls, as described by the README.
- Allows applications to combine low-latency local rules with model-backed checks.
- Includes integrations, examples, server options, tracing and evaluation tooling.

## Why and how it is useful

NeMo Guardrails is useful when building LLM applications that need policy checks around user input, generated output, retrieved content or tool actions. It provides an enforcement layer that an application can use before continuing an interaction. It does not replace application authorization, secure tool design or human oversight.

## Evidence and verification status

- [Upstream README](https://github.com/NVIDIA-NeMo/Guardrails/blob/develop/README.md)
- [Package metadata](https://github.com/NVIDIA-NeMo/Guardrails/blob/develop/pyproject.toml)
- [LICENSE](https://github.com/NVIDIA-NeMo/Guardrails/blob/develop/LICENSE.md)
- [Migration guide](https://github.com/NVIDIA-NeMo/Guardrails/blob/develop/docs/migration/0.25.mdx)
- Verified: package version, Python range, optional extras, guardrail use cases, Apache-2.0 license and migration notice.
- **API migration caveat:** README states that version 0.25.0 deprecates `LLMRails`, with removal planned no earlier than 0.27.0. New integrations should use the `Guardrails` API and follow the migration guide.
- **Security caveat:** Guardrails only enforce checks that the application configures and runs. They cannot by themselves prevent prompt injection, data disclosure or unsafe actions if callers bypass the policy layer or grant overbroad tool access.
- Not verified: guardrail effectiveness, attack detection rate, false positives, latency overhead, provider compatibility or safe operation in a production agent.
