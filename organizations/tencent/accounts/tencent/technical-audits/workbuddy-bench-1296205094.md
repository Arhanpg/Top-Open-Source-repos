# Tencent/workbuddy-bench

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/workbuddy-bench
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:20:55+00:00

## Project purpose

---

## Why this project is used

---

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: fastapi, harbor, httpx, pydantic, pyyaml, uvicorn
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/workbuddy_bench/proxy/__main__.py, src/workbuddy_bench/proxy/main.py, src/workbuddy_bench/__init__.py, src/workbuddy_bench/agents/__init__.py

## Setup and usage

- Quick start: The easiest way to run WorkBuddy Bench is to let a coding agent drive the whole
- Quick start: flow for you. This repo ships a **wbbench-run-setup skill** (under
- Quick start: .agents/skills/, also linked at .claude/skills/) that takes
- Quick start: you end-to-end — from an unconfigured checkout to a running, analyzed evaluation:
- Quick start: datasets, environment, model config, .env credentials, the job file, launching
- Quick start: the run, and finally the analysis report. Open the repo in a skill-aware agent
- Quick start: (Claude Code, CodeBuddy Code, …), invoke the skill (e.g. /wbbench-run-setup) or
- Quick start: simply ask it to *set up a WorkBuddy Bench run*, and it guides you one step at a

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/workbuddy-bench/blob/main/README.md
- README SHA: 08944c7ad16843d12e41915e0c727b06853b9b1d
- Manifests: pyproject.toml, configs/harnesses/claude-code/docker/Dockerfile, configs/harnesses/codebuddy-code/docker/Dockerfile
- Sampled source files: src/workbuddy_bench/proxy/__main__.py, src/workbuddy_bench/proxy/main.py
- Git tree state: captured
- Evidence fingerprint: 15eb7f0447ee17ae9758130880c297a96ea64f5ffc49896a53c9b1360921c9a3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
