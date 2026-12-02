# IBM/mcp-context-forge

- Company: IBM (catalogue company association; configured GitHub-account mapping remains unverified)
- GitHub account: [IBM](https://github.com/IBM)
- Repository: https://github.com/IBM/mcp-context-forge
- Default branch inspected: main
- Repository ID: 979886407
- Audit status: manual_reviewed
- Manual review scope: README and pyproject.toml inspected; source implementation not reviewed; no build or tests executed.
- Confidence: medium

## Project purpose

ContextForge is an open-source registry and gateway/proxy that federates Model Context Protocol (MCP) servers, Agent-to-Agent (A2A) servers, and REST/gRPC APIs behind unified endpoints with centralized governance, discovery and observability.

## Why this project is used

It provides a common control plane for AI clients and agents to discover and call tools, agents and APIs across heterogeneous backends, with gateway security, protocol translation and monitoring.

## Core features

- **MCP tools gateway:** Federates MCP servers and exposes tools through a unified gateway; supports protocol transport options described by the README.
- **A2A agent gateway:** Connects external agents and routes agent calls, including OpenAI-compatible and Anthropic agent integrations.
- **REST/gRPC API gateway:** Provides reverse-proxy capabilities including authentication, rate limiting, retries and gRPC-to-MCP translation.
- **Legacy API virtualization:** Can represent existing REST/gRPC services as MCP-compliant tools/servers; gRPC service discovery is described as reflection-based.
- **Plugin extensibility:** README advertises 40+ plugins for additional transports, protocols and integrations.
- **Observability:** Documents OpenTelemetry tracing and OTLP integrations such as Phoenix, Jaeger and Zipkin.
- **Federation and deployment:** Documents Redis-backed caching/federation and Docker/PyPI deployment, including multi-cluster Kubernetes deployments.

## Technology stack

- Languages: Python (the pyproject declares Python 3.12–3.14 support).
- Frameworks: FastAPI and AsyncIO are explicitly declared as project classifiers in pyproject.toml.
- Packaging/build: Python PEP 517/setuptools build backend, wheel and uv tooling; PyPI package `mcp-contextforge-gateway`.
- Protocols/integrations: MCP, A2A, REST, gRPC, JSON-RPC, WebSocket, SSE and Streamable HTTP are documented.
- Infrastructure: Docker/container deployment and Kubernetes multi-cluster deployment are documented.
- Caching/federation: Redis-backed caching/federation is stated in the README; no separate database requirement was established.
- Observability: OpenTelemetry and OTLP-compatible backends are documented.

## Setup and usage

- README documents PyPI installation and Docker/container quick-start paths.
- Python requirement in pyproject.toml: >=3.12 and <3.15.

## Limitations and caveats

- README describes a beta project classifier in pyproject.toml.
- The 40+ plugin count and integrations are maintainer-documented; no plugin compatibility matrix was independently tested.
- No deployment, security test, load test or runtime validation was performed.

## Evidence and provenance

- Upstream README: https://github.com/IBM/mcp-context-forge/blob/main/README.md
- Build/dependency manifest: https://github.com/IBM/mcp-context-forge/blob/main/pyproject.toml
- Repository owner/name and default branch cross-checked against GitHub repository search results.
- This dossier records maintainer-documented capabilities. No source build, runtime execution, test suite, deployment, benchmark or security scan was performed.

## Company attribution note

The repository is published under the GitHub account shown above. The catalogue's company-account mapping CSV currently marks this account mapping as unverified; the dossier therefore preserves that caveat instead of presenting the corporate relationship as independently verified.
