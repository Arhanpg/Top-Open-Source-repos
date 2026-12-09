# NVIDIA/NeMo-Agent-Toolkit

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/NeMo-Agent-Toolkit
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:59:08+00:00

## Project purpose

SPDX-FileCopyrightText: Copyright (c) 2024-2026, NVIDIA CORPORATION & AFFILIATES. All rights reserved. SPDX-License-Identifier: Apache-2.0

## Why this project is used

The NVIDIA NeMo Agent toolkit is an open-source library for efficiently connecting and optimizing teams of AI agents.

## Core features

- **AI Coding Agent Skills:** Use focused NeMo Agent Toolkit skills to give coding agents task-specific guidance for building, evaluating, optimizing, and observi: **AI Coding Agent Skills:** Use focused NeMo Agent Toolkit skills to give coding agents task-specific guidance for building, evaluating, optimizing, and observing workflows.
  - Evidence: README.md#🔥 New Features
- **Dynamo Runtime Intelligence:** _(experimental)_ Automatically infer per-request latency sensitivity from agent profiles and apply runtime hints for cache cont: **Dynamo Runtime Intelligence:** _(experimental)_ Automatically infer per-request latency sensitivity from agent profiles and apply runtime hints for cache control, load-aware routing, and priority-aware serving.
  - Evidence: README.md#🔥 New Features
- **Agent Performance Primitives (APP):** Introduce framework-agnostic performance primitives that accelerate graph-based agent frameworks such as LangChain, Crew: **Agent Performance Primitives (APP):** Introduce framework-agnostic performance primitives that accelerate graph-based agent frameworks such as LangChain, CrewAI, and Agno with parallel execution, speculative branching, and node-level priority routing.
  - Evidence: README.md#🔥 New Features
- **Public Plugin API for Third-Party Tools:** Build provider-managed integrations against the public NeMo Agent Toolkit plugin API instead of framework-specific : **Public Plugin API for Third-Party Tools:** Build provider-managed integrations against the public NeMo Agent Toolkit plugin API instead of framework-specific internal packages. Thank you to the maintainers of externally managed plugins including NeMo-Agent-Toolkit-Tavily, NeMo-Agent-Toolkit-Redis, NeMo-Agent-Toolkit-ATR, NeMo-Agent-Toolkit-Memanto, AffixIO NeMo Plugin, NeMo-Agent-Toolkit-hol-guard, and NeMo-Agent-Toolkit-bhived. This new workflow is intended to help third-party package maintai
  - Evidence: README.md#🔥 New Features
- **LangSmith Native Integration:** Observe end-to-end agent execution with native LangSmith tracing, run evaluation experiments, compare outcomes, and manage pro: **LangSmith Native Integration:** Observe end-to-end agent execution with native LangSmith tracing, run evaluation experiments, compare outcomes, and manage prompt versions across development and production workflows.
  - Evidence: README.md#🔥 New Features
- **FastMCP Workflow Publishing:** Publish NeMo Agent Toolkit workflows as MCP servers using the FastMCP server runtime to simplify MCP-native deployment and inte: **FastMCP Workflow Publishing:** Publish NeMo Agent Toolkit workflows as MCP servers using the FastMCP server runtime to simplify MCP-native deployment and integration.
  - Evidence: README.md#🔥 New Features
- **Migration notice:** 1.5.0 simplifies package installation and dependency management. See the Migration Guide.: **Migration notice:** 1.5.0 simplifies package installation and dependency management. See the Migration Guide.
  - Evidence: README.md#🔥 New Features
- 🛠️ **Building Agents**: Accelerate your agent development with tools that make it easier to get your agent into production.: 🛠️ **Building Agents**: Accelerate your agent development with tools that make it easier to get your agent into production.
  - Evidence: README.md#✨ Key Features
- 🧩 **Framework Agnostic:** Work side-by-side with agentic frameworks to add the instrumentation necessary for observing, profiling, and optimizing your agents. U: 🧩 **Framework Agnostic:** Work side-by-side with agentic frameworks to add the instrumentation necessary for observing, profiling, and optimizing your agents. Use the toolkit with popular frameworks such as LangChain, LlamaIndex, CrewAI, Microsoft Semantic Kernel, and Google ADK, as well as custom enterprise agentic frameworks and simple Python agents.
  - Evidence: README.md#✨ Key Features
- 🔁 **Reusability:** Build components once and use them multiple times to maximize the value from development effort.: 🔁 **Reusability:** Build components once and use them multiple times to maximize the value from development effort.
  - Evidence: README.md#✨ Key Features
- ⚡ **Customization:** Start with a pre-built agent, tool, or workflow, and customize it to your needs.: ⚡ **Customization:** Start with a pre-built agent, tool, or workflow, and customize it to your needs.
  - Evidence: README.md#✨ Key Features
- 💬 **Built-In User Interface:** Use the NeMo Agent Toolkit UI chat interface to interact with your agents, visualize output, and debug workflows.: 💬 **Built-In User Interface:** Use the NeMo Agent Toolkit UI chat interface to interact with your agents, visualize output, and debug workflows.
  - Evidence: README.md#✨ Key Features
- 📈 **Agent Insights:** Utilize NeMo Agent Toolkit instrumentation to better understand how your agents function at runtime.: 📈 **Agent Insights:** Utilize NeMo Agent Toolkit instrumentation to better understand how your agents function at runtime.
  - Evidence: README.md#✨ Key Features
- 📊 **Profiling:** Profile entire workflows from the agent level all the way down to individual tokens to identify bottlenecks, analyze token efficiency, and guid: 📊 **Profiling:** Profile entire workflows from the agent level all the way down to individual tokens to identify bottlenecks, analyze token efficiency, and guide developers in optimizing their agents.
  - Evidence: README.md#✨ Key Features
- 🔎 **Observability:** Track performance, trace execution flows, and gain insights into your agent behaviors in production.: 🔎 **Observability:** Track performance, trace execution flows, and gain insights into your agent behaviors in production.
  - Evidence: README.md#✨ Key Features

## Technology stack

- Languages: Python, Shell, Dockerfile, Jinja
- Frameworks/libraries: Unknown / not established
- Dependency names: nvidia-nat, nvidia-nat-a365
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: packages/nvidia_nat_core/src/nat/cli/main.py, packages/nvidia_nat_core/src/nat/front_ends/fastapi/main.py, packages/nvidia_nat_a2a/src/nat/plugins/a2a/__init__.py, packages/nvidia_nat_a2a/src/nat/plugins/a2a/auth/__init__.py

## Setup and usage

- 🚀 Installation: Before you begin using NeMo Agent Toolkit, ensure that you have Python 3.11, 3.12, or 3.13 installed on your system.
- 🚀 Installation: > For users who want to run the examples, it's required to clone the repository and install from source to get the necessary files required to run the examples. Please refer to the Examples documentation for more information.
- 🚀 Installation: To install the latest stable version of NeMo Agent Toolkit from PyPI, run the following command:
- 🚀 Installation: pip install nvidia-nat
- 🚀 Installation: NeMo Agent Toolkit has many optional dependencies that can be installed with the core package. Optional dependencies are grouped by framework. For example, to install the LangChain/LangGraph plugin, run the following:
- 🚀 Installation: pip install "nvidia-nat[langchain]"
- 🚀 Installation: Detailed installation instructions, including the full list of optional dependencies and their conflicts, can be found in the Installation Guide.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/NeMo-Agent-Toolkit/blob/develop/README.md
- README SHA: 8b2e2ec0ee813756b2dd90f10c87b875cd7c115d
- Manifests: pyproject.toml, docker/Dockerfile, docs/Makefile, examples/a365_example/pyproject.toml, examples/agents/pyproject.toml, examples/documentation_guides/pyproject.toml
- Sampled source files: packages/nvidia_nat_core/src/nat/cli/main.py, packages/nvidia_nat_core/src/nat/front_ends/fastapi/main.py, packages/nvidia_nat_a2a/src/nat/plugins/a2a/__init__.py, packages/nvidia_nat_a2a/src/nat/plugins/a2a/auth/__init__.py
- Git tree state: captured
- Evidence fingerprint: 39715dbf2d84e2d8ad6294e2b9251eed263f2c7733bcda7edd2a5a88cbe7256d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
