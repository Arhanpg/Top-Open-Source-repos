---
repository: harbor-framework/harbor
url: https://github.com/harbor-framework/harbor
category: ai-agents-agentic-systems
subcategory: agent-evaluation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, CLI metadata and LICENSE inspected
---

# harbor-framework/harbor

**GitHub:** [https://github.com/harbor-framework/harbor](https://github.com/harbor-framework/harbor)  
**Category:** AI agents and agentic systems / agent evaluation  
**Default branch:** `main`  
**Audit status:** Manual static review of the evaluation workflow, Python package manifest, provider extras and license. No benchmark run or sandbox session was launched.

## Technology stack

- **Language/runtime:** Python 3.12+.
- **Packaging / CLI:** uv build backend, Typer command-line application exposed as `harbor`.
- **Core dependencies:** Pydantic, LiteLLM, FastAPI, Uvicorn, WebSockets, HTTPX, JSON Schema, Tenacity and Rich.
- **Experiment and evaluation support:** Dataset/benchmark registry, agent adapters, model-provider interfaces, rollout generation and reward/optimization packages.
- **Sandbox integrations:** Optional provider extras for Daytona, Modal, E2B, Runloop, Tensorlake, GKE, EC2, Blaxel, Vercel, Hugging Face, and others listed in `pyproject.toml`.
- **License:** Apache-2.0.

## Core features

- Evaluates arbitrary agents such as Claude Code, OpenHands and Codex CLI against versioned benchmark datasets.
- Builds and shares custom benchmarks and sandboxed environments.
- Runs experiments across many environments concurrently using local Docker or external sandbox providers.
- Supports large-concurrency evaluation runs through the `--n-concurrent` option and provider-backed execution.
- Generates rollouts for reinforcement-learning optimization.
- Provides a registry for third-party benchmarks; README examples include Terminal-Bench, SWE-Bench and Aider Polyglot.
- Exposes a Python package and CLI for experiment execution, with optional integrations installed as extras.

## Why and how it is useful

Harbor is useful for systematic evaluation of coding agents and other tool-using models in reproducible environments. It provides the harness around an agent/model pair, a benchmark dataset, task environments and execution providers, enabling comparisons and repeated experiments. It is an evaluation and rollout infrastructure layer, not an agent model or autonomous coworker product.

## Evidence and verification status

- [Upstream README](https://github.com/harbor-framework/harbor/blob/main/README.md)
- [Package metadata and optional provider extras](https://github.com/harbor-framework/harbor/blob/main/pyproject.toml)
- [LICENSE](https://github.com/harbor-framework/harbor/blob/main/LICENSE)
- Verified: Python version, package entry point, framework purpose, supported benchmark workflow, declared provider extras and Apache-2.0 license.
- **Resource/cost caveat:** High-concurrency runs can create many containers or paid sandbox sessions. Provider credentials, quotas, network access and per-minute/usage costs must be considered before running large experiments.
- **Reproducibility caveat:** Benchmark results depend on dataset version, agent and model versions, prompts, sandbox resources, concurrency and provider configuration. This audit did not produce comparative scores.
- Not verified: benchmark execution, agent/model rankings, provider reliability, rollout quality, cost per task or production readiness.
