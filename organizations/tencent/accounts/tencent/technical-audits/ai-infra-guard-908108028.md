# Tencent/AI-Infra-Guard

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/AI-Infra-Guard
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-29T14:50:36+00:00

## Project purpose

A.I.G (AI-Infra-Guard) is a one-stop AI red-teaming platform from Tencent Zhuque Lab. The README describes security checks for OpenClaw, agents, AI tools and skills, MCP servers, AI infrastructure and LLM jailbreak behaviour.

## Why this project is used

Use the platform and its standalone scanners to assess security risks in AI agents, tools, model-facing infrastructure, MCP servers, skills and LLM applications.

## Core features

- **AI infrastructure scan:** standalone tooling for assessing infrastructure security risks.
- **AI safety compliance checks:** includes an AI safety compliance assessment capability.
- **LLM jailbreak evaluation:** the model scanner accepts an OpenAI-compatible API and supports configurable assessment scenarios and techniques.
- **MCP server scan:** scans an MCP server source directory or connects to an already-running service.
- **Skill scan:** audits a local Agent Skill directory.
- **Agent scan:** sends test prompts to a running agent using a target-provider configuration file.
- **OpenClaw and AI tool security checks:** the platform overview describes checks for OpenClaw and AI tools.
- **Extensible plugin/rules system:** contribution guidance describes fingerprint rules, vulnerability rules and MCP scan rules.
- **Web interface and container deployment:** Docker Compose deployment is documented, with a local interface at port 8088.

Scanner commands and installation examples are documented upstream. No security scan was run during this audit; coverage depends on scanner configuration, rules and target access.

## Technology stack

- Languages: Python, TypeScript, Go, JavaScript, HTML, Jupyter Notebook, Shell, CSS and Dockerfile
- Frameworks/libraries: Go Gin and MCP Go client packages appear in dependency evidence; Python packages include PyYAML, deepeval, httpx, Pydantic and OpenAI SDK-related dependencies.
- Dependencies: Go modules, Python project/requirements manifests and frontend package manifests are present; captured packages include scanning, HTTP, validation and reporting libraries.
- Build/package tools: Go modules, Python packaging/pip, npm-compatible frontend manifests, Docker and Docker Compose
- Runtimes: Go and Python; frontend runtime details require checking its package manifest
- Databases/storage: SQLite/MySQL driver and embedded SQLite package names appear in dependency evidence; enabled backend is configuration-dependent and not established
- Infrastructure: Docker Compose / containerized deployment documented
- Platforms: Linux/container deployment and standalone CLI scanners

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/agent/main.go, cmd/cli/main.go, cmd/yamlcheck/main.go, frontend/src/i18n/index.ts

## Setup and usage

- Other Installation Methods: **Method 2: One-Click Install Script （Recommended）**

## Limitations and caveats

- LLM Security Assessment / Jailbreak: Evaluate a model that exposes an OpenAI-compatible API.
- LLM Security Assessment / Jailbreak: pip install aig-model-scan
- LLM Security Assessment / Jailbreak: --model "gpt-4o-mini" \
- LLM Security Assessment / Jailbreak: --base_url "https://api.openai.com/v1" \
- LLM Security Assessment / Jailbreak: --api_key "your-api-key" \
- LLM Security Assessment / Jailbreak: --max_concurrent 10 \
- 🔗 More Security Tools: If you are interested in code security, we recommend A.S.E (AICGSecEval), the industry's first project-level AI-generated code security evaluation framework open-sourced by the Tencent Wukong Code Security Team.

## Evidence and provenance

- README: https://github.com/Tencent/AI-Infra-Guard/blob/main/README.md
- README SHA: b1bc9a0132318a78b6cfe61cf2bbe94999d477a2
- Manifests: Dockerfile, go.mod, agent-scan/pyproject.toml, agent-scan/requirements.txt, AIG-PromptSecurity/Dockerfile, AIG-PromptSecurity/pyproject.toml
- Sampled source files: cmd/agent/main.go, cmd/cli/main.go, cmd/yamlcheck/main.go, frontend/src/i18n/index.ts
- Git tree state: captured
- Evidence fingerprint: c8dba0482a6f6f2350c41ca31efc095ebb801cf7522f3b01de39d6fffe1bb883

## Unverified / unknown

- README-backed feature summaries have been added; complete source-code behaviour has not been exhaustively reviewed.
- Build, runtime, deployment and security testing were not performed; unestablished stack categories remain unknown.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
