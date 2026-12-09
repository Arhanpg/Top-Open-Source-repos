# aws-samples/sample-build-autonomous-ai-agents-with-amazon-bedrock-and-spring-ai

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-build-autonomous-ai-agents-with-amazon-bedrock-and-spring-ai](https://github.com/aws-samples/sample-build-autonomous-ai-agents-with-amazon-bedrock-and-spring-ai)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-build-autonomous-ai-agents-with-amazon-bedrock-and-spring-ai/blob/main/README.md)
- README blob SHA: a2fe7c27306eed421fae2d370daf67eeb7c3e5d6
- README bytes captured: 16616
- README truncated at capture limit: False
- Repository ID: 1416487871
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:10:49+00:00

### Short excerpt (up to 300 words)

> Each project keeps one Run both agents, both Spring AI turns plain Java 21+, Maven 3.9+,

### README headings

- Build Autonomous AI Agents with Amazon Bedrock and Spring AI (Java)
- Contents
- Examples
- 1. `autonomous-agent`, single autonomous agent + UI
- 2. `idp-agent`, production-grade Intelligent Document Processing
- Architecture
- Quick start (local)
- Requirements
- Deploy to AWS with Terraform
- After you clone: the exact path and commands
- 1. Clone and go into the project you want to deploy
- 2. (Optional) review or edit the variables for the environment
- File: terraform/environments/dev.tfvars   (see the table below)
- 3. Deploy. This runs terraform for you in the right order.
- What is in the tfvars file and what to change
- code/autonomous-agent/terraform/environments/dev.tfvars
- Prerequisites, once per machine
- Option A: one-command deploy (recommended)
- Optional: create an AgentCore Memory resource first and capture its id
- so the agent keeps conversation history across turns.
- Deploy the dev environment (uses terraform/environments/dev.tfvars)
- Option B: run the phases by hand
- 1. Initialize and create ONLY the ECR repository first, so there is
- somewhere to push the image to.
- 2. Build the jar, log in to ECR, build and push the ARM64 image.
- The repository is IMMUTABLE, so use a new tag for every build.
- 3. Create the IAM role and the AgentCore Runtime pointing at that image.
- Validate the deployment on AWS
- Terraform's own view of what it created
- 1. The ECR image is present

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is in the tfvars file and what to change

> Each project keeps one

### Getting started and usage: Quick start (local)

> Run both agents, both

### Architecture and design: Architecture

> Spring AI turns plain

### Technology and requirements: Requirements

> Java 21+, Maven 3.9+,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 183,826 |
| HCL | 132,400 |
| TypeScript | 74,468 |
| CSS | 42,416 |
| Shell | 25,324 |
| JavaScript | 6,701 |
| Dockerfile | 4,765 |
| HTML | 4,334 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: dependency-check-maven, resilience4j-bom, spring-ai-agentcore-bom, spring-ai-agentcore-samples, spring-ai-bom, spring-boot-starter-parent
- code/autonomous-agent-ui/Dockerfile (capture: captured)
- code/autonomous-agent-ui/package.json (capture: captured) — dependency clues: @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, typescript, vite
- code/autonomous-agent/Dockerfile (capture: captured)
- code/autonomous-agent/pom.xml (capture: captured) — dependency clues: aspectjweaver, autonomous-agent, micrometer-registry-prometheus, micrometer-tracing-bridge-otel, opentelemetry-exporter-otlp, reactor-test, resilience4j-circuitbreaker, resilience4j-reactor, resilience4j-retry, spring-ai-agentcore-browser, spring-ai-agentcore-code-interpreter, spring-ai-agentcore-evaluations, spring-ai-agentcore-memory, spring-ai-agentcore-runtime-starter, spring-ai-agentcore-samples, spring-ai-starter-mcp-client, spring-ai-starter-model-bedrock-converse, spring-boot-maven-plugin, spring-boot-starter-actuator, spring-boot-starter-test
- code/idp-agent-ui/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-21T12:00:20Z
- Last pushed: 2026-11-12T00:54:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-build-autonomous-ai-agents-with-amazon-bedrock-and-spring-ai)
- [README](https://github.com/aws-samples/sample-build-autonomous-ai-agents-with-amazon-bedrock-and-spring-ai/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-build-autonomous-ai-agents-with-amazon-bedrock-and-spring-ai/issues)
- [Releases](https://github.com/aws-samples/sample-build-autonomous-ai-agents-with-amazon-bedrock-and-spring-ai/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
