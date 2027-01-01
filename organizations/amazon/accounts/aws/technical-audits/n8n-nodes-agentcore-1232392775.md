# aws/n8n-nodes-agentcore

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/n8n-nodes-agentcore
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:19:47+00:00

## Project purpose

A **verified** n8n community node for **Amazon Bedrock AgentCore harness**. Run production-grade AI agents with isolated microVMs, real browsers, real code execution, and persistent memory, directly from your n8n workflows.

## Why this project is used

A **verified** n8n community node for **Amazon Bedrock AgentCore harness**. Run production-grade AI agents with isolated microVMs, real browsers, real code execution, and persistent memory, directly from your n8n workflows.

## Core features

- **Auto-provision & reuse** — Leave the Harness ARN blank: the node creates a harness on first run, reuses it across executions, and updates it when configuratio: **Auto-provision & reuse** — Leave the Harness ARN blank: the node creates a harness on first run, reuses it across executions, and updates it when configuration changes
  - Evidence: README.md#Features
- **Bring your own harness** — Paste a harness ARN (deployed via CLI / CloudFormation / console / Terraform) to invoke it directly, with any config field acting a: **Bring your own harness** — Paste a harness ARN (deployed via CLI / CloudFormation / console / Terraform) to invoke it directly, with any config field acting as a per-invocation override
  - Evidence: README.md#Features
- **Multi-provider models** (v0.2) — Amazon Bedrock (native), OpenAI, Google Gemini, and LiteLLM, switchable per invocation: **Multi-provider models** (v0.2) — Amazon Bedrock (native), OpenAI, Google Gemini, and LiteLLM, switchable per invocation
  - Evidence: README.md#Features
- **Managed memory** (v0.2) — auto-provisioned AgentCore Memory with configurable strategies, or bring your own Memory ARN, or disable it: **Managed memory** (v0.2) — auto-provisioned AgentCore Memory with configurable strategies, or bring your own Memory ARN, or disable it
  - Evidence: README.md#Features
- **Inline tool configuration** — AgentCore Browser, Code Interpreter, Gateway (with optional OAuth outbound auth), remote MCP servers, and inline functions: **Inline tool configuration** — AgentCore Browser, Code Interpreter, Gateway (with optional OAuth outbound auth), remote MCP servers, and inline functions
  - Evidence: README.md#Features
- **Skills** (v0.2) — AWS curated catalog, Git, S3, and filesystem-path sources: **Skills** (v0.2) — AWS curated catalog, Git, S3, and filesystem-path sources
  - Evidence: README.md#Features
- **VPC, custom containers, and filesystem mounts** (v0.2) — run in your VPC, bring a linux/arm64 ECR image, mount session storage / EFS / S3 Files: **VPC, custom containers, and filesystem mounts** (v0.2) — run in your VPC, bring a linux/arm64 ECR image, mount session storage / EFS / S3 Files
  - Evidence: README.md#Features
- **OAuth Bearer invoke** (v0.2) — invoke inbound-OAuth harnesses with a JWT stored on the AgentCore API credential: **OAuth Bearer invoke** (v0.2) — invoke inbound-OAuth harnesses with a JWT stored on the AgentCore API credential
  - Evidence: README.md#Features
- **Versions & endpoints** (v0.2) — list immutable versions, pin named endpoints, invoke by qualifier: **Versions & endpoints** (v0.2) — list immutable versions, pin named endpoints, invoke by qualifier
  - Evidence: README.md#Features
- **Structured responses** — tool-use trace, stop reason, token usage, and latency metadata on every invocation (the node consumes the AgentCore event stream and : **Structured responses** — tool-use trace, stop reason, token usage, and latency metadata on every invocation (the node consumes the AgentCore event stream and returns the completed result; it does not yet forward partial output to n8n's streaming UI)
  - Evidence: README.md#Features
- **Session persistence** — pass the same session ID across executions for multi-turn conversations: **Session persistence** — pass the same session ID across executions for multi-turn conversations
  - Evidence: README.md#Features
- **Execution limits** — max iterations, max tokens, timeout: **Execution limits** — max iterations, max tokens, timeout
  - Evidence: README.md#Features
- **Managed defaults** (0.5.0) — new nodes use AgentCore's recommended model and task-oriented system prompt when those fields are blank: **Managed defaults** (0.5.0) — new nodes use AgentCore's recommended model and task-oriented system prompt when those fields are blank
  - Evidence: README.md#Features
- **Allowed built-in tools** (0.5.0) — choose which managed built-in tools (shell, file editing, sub-agents, web fetch, and others) the agent may use; configured : **Allowed built-in tools** (0.5.0) — choose which managed built-in tools (shell, file editing, sub-agents, web fetch, and others) the agent may use; configured tools always stay available
  - Evidence: README.md#Features
- **Lifecycle hooks** (0.5.0) — Lambda allow/deny checks and SNS / EventBridge notifications before and after each invocation and tool call: **Lifecycle hooks** (0.5.0) — Lambda allow/deny checks and SNS / EventBridge notifications before and after each invocation and tool call
  - Evidence: README.md#Features

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-agentcore-control, @secretlint/secretlint-rule-preset-recommend, @types/node, @typescript-eslint/parser, eslint, eslint-plugin-n8n-nodes-base, gulp, n8n-workflow, prettier, secretlint, typescript, vitest
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: credentials/AgentCoreApi.credentials.ts, gulpfile.js, nodes/AgentCoreHarness/AgentCoreHarness.node.ts, nodes/AgentCoreHarness/descriptions/Common.ts

## Setup and usage

- Quick start: New here? **docs/QUICKSTART.md** takes you from install to
- Quick start: a working agent reply in ~5 minutes (install → credential → one prompt → multi-turn).
- Installation: This node is a **verified community node**, so it works on both **n8n Cloud** and
- Installation: **self-hosted n8n** and appears directly in the in-editor nodes panel. Add a node,
- Installation: search for **Amazon Bedrock AgentCore**, and select it. On n8n Cloud, an instance
- Installation: owner does the one-time install.
- Installation: > New to self-hosting? You can run n8n locally with a single command
- Installation: > (npx n8n), or with Docker, or on a cloud provider. See the

## Limitations and caveats

- Bearer token security (bring-your-own JWT): This path is for harnesses configured with an **inbound JWT (OIDC) authorizer**
- Bearer token security (bring-your-own JWT): only. The token is a **JWT issued by your identity provider** (e.g. Amazon
- Bearer token security (bring-your-own JWT): Cognito or any OIDC IdP), not an AWS SigV4 / Bedrock API key. The node does
- Bearer token security (bring-your-own JWT): **not** mint, exchange, or derive it — it is strictly **bring-your-own**: you
- Bearer token security (bring-your-own JWT): supply the JWT and the node passes it through verbatim as the
- Bearer token security (bring-your-own JWT): Authorization: Bearer … header. It is stored encrypted in the n8n credential
- Bearer token security (bring-your-own JWT): vault (never in the workflow JSON), read per-execution, and never logged.
- Bearer token security (bring-your-own JWT): Because you own the token, follow these practices:

## Evidence and provenance

- README: https://github.com/aws/n8n-nodes-agentcore/blob/main/README.md
- README SHA: 5cc4663698a0482e59190f9775af3f8dddd36873
- Manifests: package.json
- Sampled source files: credentials/AgentCoreApi.credentials.ts, gulpfile.js, nodes/AgentCoreHarness/AgentCoreHarness.node.ts, nodes/AgentCoreHarness/descriptions/Common.ts
- Git tree state: captured
- Evidence fingerprint: 97fdb91bbe7708db6076eaeaea16e2ea0ecde9ca3a0bbc8202362b89fca73f36

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
