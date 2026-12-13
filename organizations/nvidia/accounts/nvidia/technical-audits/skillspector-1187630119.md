# NVIDIA/SkillSpector

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/SkillSpector
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:10:18+00:00

## Project purpose

**Security scanner for AI agent skills.** Detect vulnerabilities, malicious patterns, and security risks before installing agent skills.

## Why this project is used

Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills before you install them.

## Core features

- **Multi-format input**: Scan Git repos, URLs, zip files, directories, or single files: **Multi-format input**: Scan Git repos, URLs, zip files, directories, or single files
  - Evidence: README.md#Features
- **71 vulnerability patterns** across 17 categories: prompt injection, data exfiltration, privilege escalation, supply chain, excessive agency, output handling, : **71 vulnerability patterns** across 17 categories: prompt injection, data exfiltration, privilege escalation, supply chain, excessive agency, output handling, system prompt leakage, memory poisoning, tool misuse, rogue agent, anti-refusal, trigger abuse, dangerous code (AST), taint tracking, YARA signatures, MCP least privilege, and MCP tool poisoning
  - Evidence: README.md#Features
- **Two-stage analysis**: Fast static analysis + optional LLM semantic evaluation: **Two-stage analysis**: Fast static analysis + optional LLM semantic evaluation
  - Evidence: README.md#Features
- **Live vulnerability lookups**: SC4 queries OSV.dev for real-time CVE data with optional local snapshots and a built-in fallback: **Live vulnerability lookups**: SC4 queries OSV.dev for real-time CVE data with optional local snapshots and a built-in fallback
  - Evidence: README.md#Features
- **Multiple output formats**: Terminal, JSON, Markdown, and SARIF reports: **Multiple output formats**: Terminal, JSON, Markdown, and SARIF reports
  - Evidence: README.md#Features
- **Risk scoring**: 0-100 score with severity labels and clear recommendations: **Risk scoring**: 0-100 score with severity labels and clear recommendations
  - Evidence: README.md#Features
- **Baseline / false-positive suppression**: Accept known findings via a glob-rule or fingerprint baseline so re-scans surface only *new* issues (docs): **Baseline / false-positive suppression**: Accept known findings via a glob-rule or fingerprint baseline so re-scans surface only *new* issues (docs)
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, TypeScript, JavaScript, YARA, Makefile, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @earendil-works/pi-ai, @earendil-works/pi-coding-agent, boto3, google-auth, httpx, langchain-anthropic, langchain-aws, langchain-core, langchain-openai, langgraph, langsmith, openai, packaging, pydantic, pywhatwgurl, pyyaml, regex, rich, semver, tree-sitter, tree-sitter-bash, tree-sitter-javascript, tree-sitter-typescript, typebox, typer, yara-python
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/skillspector/__init__.py, src/skillspector/_workflow_warnings.py, src/skillspector/allowed_tools.py, src/skillspector/baseline_tokens.py

## Setup and usage

- Installation: > **Open-source software notice:** This project will download and install additional third-party open source software projects. Review the license terms of these open source projects before use.
- Installation: Use **Python 3.12 or 3.13** for installation with prebuilt YARA wheels on supported
- Installation: platforms. The examples below select 3.13 explicitly; see the
- Installation: Python installation notes for newer interpreters.
- Installation: For source installs, create and activate a virtual environment first (all make
- Installation: targets assume the venv is active). Use **uv** or **pip**; the Makefile uses uv
- Installation: if available, otherwise pip.
- Installation: Once a release is available on PyPI,

## Limitations and caveats

- Gemini (via OpenAI compatibility layer): export SKILLSPECTOR_PROVIDER=openai
- Gemini (via OpenAI compatibility layer): export OPENAI_API_KEY="YOUR_GEMINI_API_KEY"
- Gemini (via OpenAI compatibility layer): export OPENAI_BASE_URL="https://generativelanguage.googleapis.com/v1beta/openai/"
- Gemini (via OpenAI compatibility layer): export SKILLSPECTOR_MODEL=gemini-3.5-flash
- Gemini (via OpenAI compatibility layer): skillspector scan ./my-skill/
- Limitations: - **Non-English content**: May miss patterns in other languages
- Limitations: - **Image-based attacks**: Cannot analyze text in images
- Limitations: - **Encrypted/binary code**: Cannot analyze compiled or encrypted content

## Evidence and provenance

- README: https://github.com/NVIDIA/SkillSpector/blob/main/README.md
- README SHA: 8ec2e9ced08ca1305c908126002e6c1be60394b7
- Manifests: Dockerfile, Makefile, package.json, pyproject.toml
- Sampled source files: src/skillspector/__init__.py, src/skillspector/_workflow_warnings.py, src/skillspector/allowed_tools.py, src/skillspector/baseline_tokens.py
- Git tree state: captured
- Evidence fingerprint: a0c1e7cef5cc85d5dddcc71ac4d1e058d7929cc27643e2b731d8495011906ad4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
