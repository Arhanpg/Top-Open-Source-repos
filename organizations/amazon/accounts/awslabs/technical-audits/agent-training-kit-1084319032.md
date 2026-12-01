# awslabs/agent-training-kit

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agent-training-kit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:48:04+00:00

## Project purpose

Agent Training Kit (ATK) makes Strands Agents trainable — agents learn from their tool usage and task execution results, improving through experience. ATK adapts rLLM for Strands Agents, handling agent execution, trajectory collection, and reinforcement learning.

## Why this project is used

Agent Training Kit (ATK) makes Strands Agents trainable — agents learn from their tool usage and task execution results, improving through experience. ATK adapts rLLM for Strands Agents, handling agent execution, trajectory collection, and reinforcement learning.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: agentboost/__init__.py, agentboost/agents/__init__.py, agentboost/agents/hermes_tool_use_template.py, agentboost/agents/strands_agent.py

## Setup and usage

- Installation: curl -LsSf https://astral.sh/uv/install.sh | sh
- Installation: uv venv ~/venv/agentboost --python=3.12
- Installation: source ~/venv/agentboost/bin/activate
- Installation: git clone https://github.com/rllm-org/rllm
- Installation: git checkout 1fc3c4babfe9a63d809d6bf9a9011df777f30c91
- Installation: git submodule update --init --recursive
- Quick Start - Tau2-Bench: Checkout the Tau2 README.md
- Tool Usage 🔧: During training on coding tasks, Strands Agents decide when to test their code using

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/agent-training-kit/blob/main/README.md
- README SHA: 7272ac2bf229efeabecbf978e2f02e5f6b934374
- Manifests: setup.py
- Sampled source files: agentboost/agents/hermes_tool_use_template.py, agentboost/agents/strands_agent.py
- Git tree state: captured
- Evidence fingerprint: 52ab45ee7a50bdcffbc5a698275a4447be2fe51ef160f4cf3f998eff106c7090

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
