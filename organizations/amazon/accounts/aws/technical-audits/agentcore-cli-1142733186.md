# aws/agentcore-cli

- Company: Amazon Web Services
- GitHub account: [aws](https://github.com/aws)
- Repository: https://github.com/aws/agentcore-cli
- Default branch inspected: v1.x
- Repository ID: 1142733186
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build metadata and selected implementation files inspected; no build, AWS API operation, deployment, test, agent invocation or log-delivery test executed.
- Confidence: high for documented capabilities and selected source behaviour; medium for environment compatibility.

## Project purpose

AgentCore CLI is a Node.js/TypeScript command-line tool and interactive terminal UI for creating, configuring, building, deploying, invoking and observing Amazon Bedrock AgentCore agents. It supports both managed Harness resources and user-owned Runtime code projects.

## Why this project is used

Agent developers use one CLI to scaffold agent projects, provision AgentCore resources through AWS CDK, deploy managed harnesses or runtime code, invoke agents, inspect logs/traces and manage agent lifecycle tasks without manually orchestrating every AWS service call.

## Core features

- **Interactive terminal UI and scriptable CLI:** The package provides a guided TUI and flag-driven CLI commands with machine-readable JSON output for scripts and coding agents.
- **Project and resource scaffolding:** `agentcore create` scaffolds a project with `agentcore/agentcore.json` and a CDK app; `agentcore add` registers Harnesses and Runtimes with resource specifications.
- **Managed Harness support:** A Harness is configured declaratively in YAML with model, system prompt, tools and skills; the CLI deploys it to AgentCore and provides invoke flows.
- **Runtime templates and custom code:** The CLI scaffolds Python/TypeScript Runtime templates or registers an existing runtime folder with protocol metadata for HTTP, MCP, A2A or AG-UI.
- **Build and deployment lifecycle:** Project commands include dev, build, deploy and remove flows, with CodeZip/container build modes, target-account/region configuration and AWS CDK resource deployment.
- **Agent invocation and local development:** `agentcore invoke` invokes named/id/ARN harnesses; `agentcore dev` runs runtimes locally or deploys harnesses and prints invocation guidance, including Agent Inspector browser mode.
- **Logs, traces and status inspection:** The CLI includes project-level status, logs and traces commands and uses AWS CloudWatch/X-Ray/OpenTelemetry components for operational visibility.
- **Provider and credential configuration:** Templates support Amazon Bedrock and additional model providers such as Anthropic, OpenAI, Gemini and compatible endpoints; API keys are stored locally then provisioned through AgentCore Identity on deploy.
- **Runtime protocol options:** Runtime projects can register HTTP, MCP, A2A and AG-UI protocol types; a Dockerfile selects container builds, otherwise code-zip build is used.

## Technology stack

- Languages: TypeScript, JavaScript (bundled output)
- Frameworks/libraries: Node.js; AWS CDK; Amazon Bedrock AgentCore SDK/runtime; Strands Agents SDK in templates; Model Context Protocol (MCP); A2A; AG-UI; React/Ink terminal UI; OpenTelemetry
- Dependencies: AWS SDK v3 clients for Bedrock AgentCore, IAM, CloudFormation, S3, Secrets Manager, STS, CloudWatch Logs and X-Ray, @aws-cdk/toolkit-lib, @aws/agent-inspector, bedrock-agentcore, @strands-agents/sdk in templates, commander, ink, react, zod, yaml, winston, OpenTelemetry SDK/exporters
- Build/package tools: Bun 1.4.0; TypeScript 5; npm global package distribution; Vitest; Bun test runner; Prettier/Oxlint
- Runtimes: Node.js >=20.12.0; Bun for repository development/build/test
- Databases/storage: Not established / not applicable
- Infrastructure: Amazon Bedrock AgentCore control/data planes; AWS CDK/CloudFormation; AgentCore Identity; CloudWatch Logs and X-Ray; S3 and AWS service APIs
- Platforms: macOS; Linux; Windows; package compile scripts provide x64 and ARM64 variants

## Setup and usage

- Install Node.js 20.12 or later and configure AWS credentials using the AWS CLI credential chain; Python templates additionally require `uv`.
- Install the published CLI with `npm install -g @aws/agentcore`; the README warns that the older Python Bedrock AgentCore Starter Toolkit also installs an `agentcore` command and should be removed to avoid a name conflict.
- Run `agentcore create --name MyProject`, then add a Harness or Runtime. For a managed assistant use `agentcore add harness`; for custom code use a template such as `agentcore create --template agent-python-strands` or register existing code using `agentcore add runtime`.
- Set the AWS account/region target and required model-provider credentials, then run `agentcore dev`, `agentcore build` and `agentcore deploy`; invoke a deployed Harness with `agentcore invoke`.
- For local development from source, package.json uses Bun scripts for build, typecheck, tests, E2E tests and platform-specific binary compilation.
- README, package.json, project handler, TypeScript agent template and package scripts were inspected; no CLI install, AWS account call, CDK deployment, agent creation, invocation or trace/log retrieval was run.

## Limitations and caveats

- The CLI is an orchestration front end; AWS credentials, IAM permissions, service quotas, model access, AgentCore resources and account/region configuration are still required.
- Managed Harnesses and custom Runtimes are different execution models; `add runtime` registers an existing code directory and does not generate the implementation itself.
- Model-provider API keys are sensitive; the README describes local env-file storage and provisioning into AgentCore Identity, so the generated project and local credentials must be protected.
- Python templates require `uv`; runtimes and container builds have separate requirements from the CLI itself.
- AgentCore APIs, CDK resource schemas, provider support and runtime protocols evolve; pin CLI versions and validate target account capabilities before production use.
- No install, build, AWS deployment, agent invocation, model call, security review or E2E test was performed.

## Evidence and provenance

- Upstream README: https://github.com/aws/agentcore-cli/blob/v1.x/README.md
- README blob SHA recorded in catalogue evidence: `59aaa8eb450144fadec78c4092f464c976ee2304`
- Package/build metadata inspected: package.json, tsconfig.json, vitest.e2e.config.ts
- Selected source files inspected: README.md, package.json, src/handlers/project/index.ts, src/assets/templates/agent-typescript-strands/main.ts
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, deployment, security or performance audit.
