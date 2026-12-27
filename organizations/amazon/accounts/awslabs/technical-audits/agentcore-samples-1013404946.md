# awslabs/agentcore-samples

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agentcore-samples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T23:14:01+00:00

## Project purpose

Amazon Bedrock AgentCore Samples

## Why this project is used

Amazon Bedrock Agentcore accelerates AI agents into production with the scale, reliability, and security, critical to real-world deployment.

## Core features

- **Runtime** — Secure, serverless runtime for deploying agents and tools at scale: **Runtime** — Secure, serverless runtime for deploying agents and tools at scale
  - Evidence: README.md#🧩 01-features/
- **Gateway** — Convert APIs, Lambda functions, and services into MCP-compatible tools: **Gateway** — Convert APIs, Lambda functions, and services into MCP-compatible tools
  - Evidence: README.md#🧩 01-features/
- **Identity** — Agent identity and access management across AWS and third-party apps: **Identity** — Agent identity and access management across AWS and third-party apps
  - Evidence: README.md#🧩 01-features/
- **Memory** — Managed memory infrastructure for personalized agent experiences: **Memory** — Managed memory infrastructure for personalized agent experiences
  - Evidence: README.md#🧩 01-features/
- **Tools** — Built-in Code Interpreter, Browser Tool, Web Search Tool: **Tools** — Built-in Code Interpreter, Browser Tool, Web Search Tool
  - Evidence: README.md#🧩 01-features/
- **Observability** — Trace, debug, and monitor agent performance with OpenTelemetry: **Observability** — Trace, debug, and monitor agent performance with OpenTelemetry
  - Evidence: README.md#🧩 01-features/
- **Evaluation** — Built-in and custom evaluators for on-demand and online evaluation: **Evaluation** — Built-in and custom evaluators for on-demand and online evaluation
  - Evidence: README.md#🧩 01-features/
- **Policy** — Fine-grained access control with Cedar policies: **Policy** — Fine-grained access control with Cedar policies
  - Evidence: README.md#🧩 01-features/

## Technology stack

- Languages: Python, TypeScript, Shell, JavaScript, HTML, HCL, Jupyter Notebook, CSS, Dockerfile, Java, Makefile, Cedar, C, jq, Swift, Go Template, Vim Snippet, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, botocore, ipykernel, jupyter, jupyterlab, langfuse, notebook, requests, urllib3
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: 00-getting-started/app/agent/main.py, 01-features/02-host-your-agent/01-runtime/03-advanced/03-bidirectional-streaming/04-pipecat-sonic-ws/client/src/app.js, 01-features/02-host-your-agent/01-runtime/03-advanced/03-bidirectional-streaming/05-bidirectional-streaming-webrtc/server/server.py, 01-features/02-host-your-agent/01-runtime/03-advanced/12-egress-coding-execution/broker/src/main.py

## Setup and usage

- Quick start with the AgentCore CLI: Follow Build a customer-support agent for one complete path: install the tested CLI version without replacing your global installation, run the offline tests, try the agent locally, deploy it in a sandbox, and clean up. Local model calls and deployed resources can incur charges. Check the sample’s prerequisites and verify the account before deploym
- Quick start with the AgentCore CLI: Already using CDK, CloudFormation, Terraform or direct service APIs? Use the setup that matches your chosen sample. A working infrastructure-as-code example does not need an additional CLI project.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/agentcore-samples/blob/main/README.md
- README SHA: 06b40c49d886d85548bd6c4372a267185c8a2904
- Manifests: pyproject.toml, requirements.txt, 01-features/01-harness/requirements.txt, 03-integrations/AgentOps-Langfuse/Dockerfile, 03-integrations/AgentOps-Langfuse/requirements.txt, 03-integrations/bedrock-agent/requirements.txt
- Sampled source files: 00-getting-started/app/agent/main.py, 01-features/02-host-your-agent/01-runtime/03-advanced/03-bidirectional-streaming/04-pipecat-sonic-ws/client/src/app.js, 01-features/02-host-your-agent/01-runtime/03-advanced/03-bidirectional-streaming/05-bidirectional-streaming-webrtc/server/server.py, 01-features/02-host-your-agent/01-runtime/03-advanced/12-egress-coding-execution/broker/src/main.py
- Git tree state: captured
- Evidence fingerprint: 06f9e877eba132c8ddaf96bca2687a4fd8fcc787cf1edd3e68a29f6485a0fcf2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
