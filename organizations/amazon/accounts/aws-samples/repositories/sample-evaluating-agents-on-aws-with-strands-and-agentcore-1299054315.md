# aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore](https://github.com/aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore/blob/main/README.md)
- README blob SHA: 74ca1ee536821705b5edecc4c25d35fe7993d71d
- README bytes captured: 39611
- README truncated at capture limit: False
- Repository ID: 1299054315
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Universal three-layer evaluation SDK for AI agents, with a reference deployment on Amazon Bedrock AgentCore and Strands.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:31:13+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore.git cd The diagrams below are Python 3.14+ uv package This implementation follows AWS

### README headings

- agentic-evaluation
- Prerequisites
- SDK quickstart (no AWS, <60s)
- Use it for *your* agent
- Reference deployment: car-auction dealer search
- What You'll Build
- Architecture
- Data Ingestion Pipeline
- Agent Runtime Architecture
- Three-Layer Evaluation Framework
- How each layer runs at build time (offline) vs. in production (online)
- Production Evaluation Architecture
- Six-Stage Deployment Pipeline
- Prerequisites
- AWS Service Quotas
- Quick Start
- 1. Clone and Set Up Environment
- 2. Configure AWS Credentials
- 3. Verify Amazon Bedrock Access
- 4. Deploy CDK Infrastructure
- 5. Run Build-Time Quality Checks
- Run all tests (excluding deployed infrastructure tests)
- Run unit tests only (fast, no AWS/LLM calls)
- Run full evaluation pipeline with LLM judges (requires Amazon Bedrock access)
- Run deployed tests only after reviewing request cost and approving this exact
- account/region. The test harness re-verifies STS before every deployed test.
- The six real end-to-end tests in tests/integration/test_real_agent_eval.py skip
- unless you also point them at your deployed runtime. Both variables are needed:
- the runtime withholds the privileged trajectory/usage telemetry from callers
- that do not present the evaluation token. Get the runtime ARN from

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: SDK quickstart (no AWS, <60s)

> git clone https://github.com/aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore.git cd

### Architecture and design: Architecture

> The diagrams below are

### Technology and requirements: Prerequisites

> Python 3.14+ uv package

### Limitations and security: Security

> This implementation follows AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 462,423 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, pyyaml, requests, strands-agents, strands-agents-evals
- examples/vehicle-auction-agent/agent/Dockerfile (capture: captured)
- examples/vehicle-auction-agent/agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, lancedb, mcp, mcp-proxy-for-aws, numpy, pandas, strands-agents
- examples/vehicle-auction-agent/cdk/pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs
- examples/vehicle-auction-agent/lambda/functions/data_ingestion/pyproject.toml (capture: captured) — dependency clues: boto3
- examples/vehicle-auction-agent/lambda/functions/dealer_api/pyproject.toml (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 3
- Last updated: 2026-11-03T02:44:11Z
- Last pushed: 2026-11-14T00:19:25Z
- Topics: agent-evaluation, amazon-bedrock, aws, bedrock-agentcore, generative-ai, llm, strands

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore)
- [README](https://github.com/aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-evaluating-agents-on-aws-with-strands-and-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
