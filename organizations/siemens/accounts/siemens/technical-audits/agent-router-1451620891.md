# siemens/agent-router

- Company: Siemens catalogue account association
- GitHub account: [siemens](https://github.com/siemens)
- Repository: https://github.com/siemens/agent-router
- Default branch inspected: main
- Repository ID: 1451620891
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build manifests and selected implementation files inspected; no build, test, runtime, provider API call, deployment, benchmark or security run executed.
- Confidence: high for documented purpose/features; medium for dependency/runtime categorization.

## Project purpose

Agent Router is an open-source control plane for AI and agent traffic, built on Envoy and Envoy Gateway. It exposes a consistent OpenAI-compatible API across hosted model providers, self-hosted inference backends and MCP servers.

## Why this project is used

Platform teams use it as a centralized AI gateway to manage credentials, routing, quotas, failover and usage attribution while application teams call a consistent API regardless of the selected provider or self-hosted backend.

## Core features

- **OpenAI-compatible entry point:** The README documents a unified OpenAI-compatible API for hosted model providers, self-hosted inference and MCP servers.
- **Two-tier gateway architecture:** Tier One provides centralized authentication, top-level routing and global rate limiting; Tier Two provides fine-grained access control and endpoint picking for self-hosted serving clusters.
- **Multi-provider routing:** The README lists support for OpenAI, Azure OpenAI, Gemini, Vertex AI, Amazon Bedrock, Mistral, Cohere, Groq, Together AI, DeepInfra, DeepSeek, Hunyuan, SambaNova, Grok, Anthropic and other providers.
- **Credential and backend security policies:** Source includes backend-auth implementations for provider API keys and cloud identity mechanisms, plus token providers and BackendSecurityPolicy controllers.
- **MCP server routing and proxy:** The CLI accepts MCP server configuration files/JSON; source includes MCP routing, OAuth/session/authorization, proxy and server-side handlers.
- **Kubernetes API and controller integration:** The source includes controllers and API types for AIGatewayRoute, AIServiceBackend and BackendSecurityPolicy resources; README documents deployment through Envoy Gateway.
- **Standalone CLI and health/metrics:** The `aigw` CLI provides `run`, `healthcheck` and Envoy-download commands; its admin server exposes `/metrics` and `/health` endpoints.

## Technology stack

- Languages: Go, TypeScript, JavaScript, MDX, CSS, Go templates
- Frameworks/libraries: Envoy Proxy; Envoy Gateway; Kubernetes controller-runtime; Gateway API; Model Context Protocol (MCP)
- Dependencies: Go module dependencies include provider SDKs (OpenAI, Anthropic, Cohere, AWS, Azure and Google), Envoy Gateway / Go control-plane APIs, Kubernetes client-go and controller-runtime, OpenTelemetry, Prometheus, Docusaurus site tooling
- Build/package tools: Go modules (Go 1.27.3 in inspected go.mod); Make and container/Helm build tooling; npm for Docusaurus docs site
- Runtimes: Go 1.27.3; Kubernetes and Envoy Gateway for cluster deployment; Standalone CLI can run locally
- Databases/storage: Not established / not applicable
- Infrastructure: Envoy / Envoy Gateway data plane; Kubernetes CRDs/controllers; LLM provider APIs; MCP servers; OpenTelemetry/Prometheus metrics
- Platforms: Local standalone OpenAI-compatible router; Kubernetes clusters with Envoy Gateway

## Setup and usage

- For a local OpenAI-compatible router, the README documents `OPENAI_API_KEY=... aigw run`, then configuring clients to use `http://localhost:1975/v1`.
- For Kubernetes deployment, use the Getting Started guide and Envoy Gateway integration; the CLI also supports a configuration YAML and MCP server config.
- Provider credentials, model routes, backend policies and quotas must be configured for the desired providers/backends.
- The upstream README states the project was formerly Envoy AI Gateway and has moved to `theagentrouter/agent-router`; its CRDs, CLI name and Go module path remain `aigateway.envoyproxy.io`, `aigw` and `github.com/envoyproxy/ai-gateway`.
- README, go.mod, CLI and selected backend-auth/controller/MCP source paths were inspected; no gateway startup, Kubernetes deployment, provider request or traffic test was performed.

## Limitations and caveats

- This repository's README identifies the project as an Agentic AI Foundation project formerly Envoy AI Gateway; the Siemens account path is a catalogue association and is not evidence that Siemens authored or governs the upstream project.
- Routing, credentials, quota/failover and MCP capabilities depend on explicit gateway/provider configuration and deployment prerequisites.
- Kubernetes deployments require Envoy Gateway and applicable CRDs/controllers; local standalone mode is not equivalent to a production multi-tenant control plane.
- No provider API call, token issuance, Kubernetes deployment, MCP connection, rate-limit test or load test was run.

## Evidence and provenance

- Upstream README: https://github.com/siemens/agent-router/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `b045824b39b25f59436dd3a5cd6d5193a6065c0c`
- Manifest(s) inspected: go.mod; site/package.json
- Selected implementation files inspected: cmd/aigw/main.go, internal/controller/ai_gateway_route.go, internal/backendauth/auth.go, internal/mcpproxy/mcpproxy.go
- Company/account mapping: verified in `config/company_accounts.csv`; where the upstream project itself identifies a different foundation/maintainer context, that distinction is stated above.
- This is a manual documentation/manifest and selected-source review, not an exhaustive code, build, test, security or performance audit.
