---
repository: langchain-ai/langchain
url: https://github.com/langchain-ai/langchain
category: ai-agents-agentic-systems
subcategory: agent-frameworks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, LangChain v1/core/classic package manifests and LICENSE inspected
---

# langchain-ai/langchain

**GitHub:** [https://github.com/langchain-ai/langchain](https://github.com/langchain-ai/langchain)  
**Category:** AI agents and agentic systems / agent frameworks  
**Default branch:** `master`  
**Audit status:** Manual static review of the current framework overview, Python package manifests and license. No model provider, tool integration or agent workflow was executed.

## Technology stack

- **Language/runtime:** Python 3.11+ for the inspected current package manifests; repository also links a JavaScript/TypeScript counterpart.
- **Core packages:** `langchain` v1.5.2, `langchain-core` v1.8.6 and `langchain-classic` v1.1.0 in the inspected manifests.
- **Agent/orchestration layer:** LangChain v1 depends on `langchain-core` and LangGraph; LangGraph is the dedicated low-level stateful orchestration framework.
- **Model integrations:** Optional partner packages for OpenAI, Anthropic, Google, Azure, AWS, Cohere, Hugging Face, Ollama, Mistral, Groq, DeepSeek, xAI and others.
- **Common dependencies:** Pydantic, HTTPX, PyYAML, Tenacity, LangSmith and provider-specific packages.
- **Observability ecosystem:** LangSmith for tracing, evaluation, debugging and deployment-related workflows.
- **License:** MIT.

## Core features

- Provides interoperable interfaces for chat models, embeddings, vector stores, retrievers and tools.
- Supports building LLM-powered applications and agents with composable components and third-party integrations.
- Current LangChain v1 is the higher-level agent/application framework built on `langchain-core` and LangGraph.
- LangGraph provides lower-level control for long-running, stateful and complex agent workflows.
- Provider integrations are distributed as optional packages, so teams can select the model and vendor adapters they need.
- The repository retains `langchain-classic` as a separate package for legacy chains and APIs; its manifest is distinct from the v1 `langchain` package.
- Integrates with LangSmith for observability, evaluation and debugging.

## Why and how it is useful

LangChain is useful when building LLM applications that need reusable model/tool abstractions and a broad provider integration ecosystem. Its higher-level APIs can speed up prototyping, while LangGraph offers more explicit control over stateful agent execution. For new projects, distinguish the current `langchain` v1 package from the separate `langchain-classic` package rather than assuming the old monolithic API surface remains unchanged.

## Evidence and verification status

- [Upstream README](https://github.com/langchain-ai/langchain/blob/master/README.md)
- [LangChain v1 package metadata](https://github.com/langchain-ai/langchain/blob/master/libs/langchain_v1/pyproject.toml)
- [LangChain Core package metadata](https://github.com/langchain-ai/langchain/blob/master/libs/core/pyproject.toml)
- [LangChain Classic package metadata](https://github.com/langchain-ai/langchain/blob/master/libs/langchain/pyproject.toml)
- [Root LICENSE](https://github.com/langchain-ai/langchain/blob/master/LICENSE)
- Verified: current project/product positioning, Python package versions and dependencies, provider extras, LangGraph relationship, separate classic package and MIT code license.
- **Version/migration caveat:** Package layouts and API boundaries have evolved. Follow the current v1 documentation for new development; legacy chain-based imports may belong to `langchain-classic`.
- Not verified: any model provider's behavior, agent reliability, deployment topology, latency/cost, or benchmark results.
