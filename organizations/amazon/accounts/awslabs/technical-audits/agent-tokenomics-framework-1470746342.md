# awslabs/agent-tokenomics-framework

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agent-tokenomics-framework
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:43:48+00:00

## Project purpose

**Optimize, govern and explain the token cost of agentic AI workloads on Amazon Bedrock AgentCore.**

## Why this project is used

Reference implementation for optimizing, governing and observing the token cost of multi-agent AI applications on Amazon Bedrock AgentCore and Strands Agents: prompt caching, context management, model routing, usage plans, dollarized analytics and A/B benchmarks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, Dockerfile, CSS, JavaScript, Makefile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: PyJWT, aws-cdk-lib, aws-opentelemetry-distro, bedrock-agentcore, boto3, constructs, mypy, ruff, strands-agents, strands-agents-tools
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: infra/app.py, src/app-plane/__init__.py, src/app-plane/agents/__init__.py, src/app-plane/agents/knowledge/__init__.py

## Setup and usage

- Usage: The framework is built to run as a continuous loop. You can enter at any step:
- Usage: 1. **Fix it.** Enable patterns on the **Feature flags** page (or build them in with the Agent
- Usage: Skill), then run a **Benchmark** against a baseline to confirm the cost benefit.
- Usage: 2. **See it.** Chat as bob or eva in the Chat UI, then watch cost by agent, user and window on
- Usage: **Analytics**. Ask the **Advisor** what to improve next.
- Usage: 3. **Control it.** Set usage plans on **Governance** and watch limits fire in the enforcement
- Usage: event log as traffic grows. Then repeat.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/agent-tokenomics-framework/blob/main/README.md
- README SHA: 61949fc63745720c3ca666b12922e9c04d3ce173
- Manifests: Makefile, pyproject.toml, infra/requirements.txt, src/app-plane/Dockerfile, src/app-plane/requirements.txt, src/control-plane/requirements.txt
- Sampled source files: infra/app.py, src/app-plane/agents/__init__.py
- Git tree state: captured
- Evidence fingerprint: 0e06089f2d7263215ea2692e71326f519e599c73e21cbbf0145a213b000b0870

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
