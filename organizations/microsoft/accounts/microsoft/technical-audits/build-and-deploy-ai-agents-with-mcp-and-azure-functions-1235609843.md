# microsoft/Build-and-deploy-AI-Agents-with-MCP-and-Azure-Functions

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build-and-deploy-AI-Agents-with-MCP-and-Azure-Functions
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:35:49+00:00

## Project purpose

--- lab: title: TechLab: Build and deploy AI Agents with MCP and Azure Functions-Ignite 2025 description: level: 300 duration: 90 minutes islab: true primarytopics: ---

## Why this project is used

--- lab: title: TechLab: Build and deploy AI Agents with MCP and Azure Functions-Ignite 2025 description: level: 300 duration: 90 minutes islab: true primarytopics: ---

## Core features

- **MCP tool registration**: You implemented the @app.mcp_tool_trigger decorator with ToolPropertyList schema definitions to register Azure Functions as discovera: **MCP tool registration**: You implemented the @app.mcp_tool_trigger decorator with ToolPropertyList schema definitions to register Azure Functions as discoverable MCP tools (save_snippet, get_snippet, deep_wiki, code_style, generate_comprehensive_documentation).
  - Evidence: README.md#Technical implementation highlights
- **Automated vector embedding**: You leveraged the @app.embeddings_input binding with path expressions like {code} and {arguments.snippet} to automatically gener: **Automated vector embedding**: You leveraged the @app.embeddings_input binding with path expressions like {code} and {arguments.snippet} to automatically generate embeddings before your function executes, eliminating manual Azure OpenAI client code.
  - Evidence: README.md#Technical implementation highlights
- **Vector database configuration**: You explored how Cosmos DB is configured with DiskANN vector search using the VectorEmbedding container policy, enabling fast: **Vector database configuration**: You explored how Cosmos DB is configured with DiskANN vector search using the VectorEmbedding container policy, enabling fast semantic retrieval with cosine distance similarity.
  - Evidence: README.md#Technical implementation highlights
- **Microsoft agent framework integration**: You examined how ChatAgent instances are created with AzureOpenAIResponsesClient, configured with system prompts and : **Microsoft agent framework integration**: You examined how ChatAgent instances are created with AzureOpenAIResponsesClient, configured with system prompts and custom tools, and wrapped by AgentFunctionApp for Durable Functions integration with automatic state management.
  - Evidence: README.md#Technical implementation highlights
- **Multi-agent orchestration**: You implemented the documentation_orchestration function that demonstrates how to coordinate multiple agents (DeepWiki and CodeSt: **Multi-agent orchestration**: You implemented the documentation_orchestration function that demonstrates how to coordinate multiple agents (DeepWiki and CodeStyle) in sequence using Durable Functions, sharing context through conversation threads.
  - Evidence: README.md#Technical implementation highlights
- **End-to-end testing**: You tested your implementation through multiple interfaces:: **End-to-end testing**: You tested your implementation through multiple interfaces:
  - Evidence: README.md#Technical implementation highlights
- HTTP requests using REST Client extension.: HTTP requests using REST Client extension.
  - Evidence: README.md#Technical implementation highlights
- Local MCP endpoint via GitHub Copilot connected to http://localhost:7071.: Local MCP endpoint via GitHub Copilot connected to http://localhost:7071.
  - Evidence: README.md#Technical implementation highlights
- Cloud MCP endpoint via GitHub Copilot connected to deployed Azure Function app.: Cloud MCP endpoint via GitHub Copilot connected to deployed Azure Function app.
  - Evidence: README.md#Technical implementation highlights
- Durable Task Scheduler dashboard for monitoring orchestrations.: Durable Task Scheduler dashboard for monitoring orchestrations.
  - Evidence: README.md#Technical implementation highlights

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- 1. Azure Functions as an AI Integration Platform:: You've built a complete serverless application using Azure Functions that serves both as a traditional API and as an MCP tool provider for AI assistants. This demonstrates how Azure Functions provides an ideal foundation for AI-powered applications, offering serverless scalability with minimal infrastructure overhead.

## Evidence and provenance

- README: https://github.com/microsoft/Build-and-deploy-AI-Agents-with-MCP-and-Azure-Functions/blob/main/README.md
- README SHA: d9f47618cf077430c863b47157ae311221e3d250
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 8c6ac38ea27fc6b77ca1af2833f4b45d6dcf686b5e17b651a7bd1e7671b0ea21

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
