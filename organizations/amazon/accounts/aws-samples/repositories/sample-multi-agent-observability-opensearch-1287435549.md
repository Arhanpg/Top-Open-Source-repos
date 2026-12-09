# aws-samples/sample-multi-agent-observability-opensearch

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-agent-observability-opensearch](https://github.com/aws-samples/sample-multi-agent-observability-opensearch)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-agent-observability-opensearch/blob/main/README.md)
- README blob SHA: 8c63f9fb55ba8eadfe874180a75a15affbc4d0dd
- README bytes captured: 15285
- README truncated at capture limit: False
- Repository ID: 1287435549
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Trace cascading decision failures with a blame graph on Amazon OpenSearch — companion code for the AWS blog post

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T19:01:39+00:00

### Short excerpt (up to 300 words)

> source .env source .venv/bin/activate Researcher → Risk Analyst **AWS account** with Bedrock See CONTRIBUTING for more

### README headings

- Multi-Agent Observability with Amazon OpenSearch — The Blame Game
- Architecture
- Stack
- Prerequisites
- Deployment
- Full deploy (creates CFN stack, waits for domain ~15-20 min, creates indices)
- Deploy and immediately run all scenarios
- Load sample data for dashboard exploration
- Why OpenSearch UI
- Usage
- Run all 3 scenarios
- Run a specific scenario
- Streamlit UI (local demo app)
- Configuration
- Demo Scenarios
- Key Concepts
- Dashboards in OpenSearch UI
- Project Structure
- Cleanup
- Delete the CloudFormation stack (removes the OpenSearch domain)
- Cost Estimate
- Attribution
- Security
- Responsible AI
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> source .env source .venv/bin/activate

### Architecture and design: Architecture

> Researcher → Risk Analyst

### Technology and requirements: Prerequisites

> **AWS account** with Bedrock

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 150,111 |
| Shell | 7,756 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, numpy, opensearch-py, requests, strands-agents, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-11T10:01:49Z
- Last pushed: 2026-08-11T10:01:03Z
- Topics: ai-agents, amazon-bedrock, amazon-opensearch, aws, multi-agent, observability, python, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-agent-observability-opensearch)
- [README](https://github.com/aws-samples/sample-multi-agent-observability-opensearch/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-agent-observability-opensearch/issues)
- [Releases](https://github.com/aws-samples/sample-multi-agent-observability-opensearch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
