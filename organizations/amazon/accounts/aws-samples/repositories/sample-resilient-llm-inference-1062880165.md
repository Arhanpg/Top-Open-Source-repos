# aws-samples/sample-resilient-llm-inference

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-resilient-llm-inference](https://github.com/aws-samples/sample-resilient-llm-inference)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-resilient-llm-inference/blob/main/README.md)
- README blob SHA: 4ce7c24c8dab6a86dcff003dab07f138b0b01119
- README bytes captured: 20388
- README truncated at capture limit: False
- Repository ID: 1062880165
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repo presents resilience patterns for scaling inference for Generative AI workloads on AWS: Bedrock cross-Region inference, AWS account sharding, and intelligent routing with LLM gateways.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:16:47+00:00

### Short excerpt (up to 300 words)

> uv sync # This uv sync # This See CONTRIBUTING for more

### README headings

- Improving Resilience of Generative AI Applications with LLM Gateway and Amazon Bedrock
- Prerequisites
- Required Software
- AWS Configuration
- Installation
- Clone and setup project
- Install dependencies (uv will create virtual environment automatically)
- Make scripts executable
- Testing All Resilience Patterns
- 1. Amazon Bedrock Cross-Region Inference (CRIS)
- 2. AWS Account Sharding
- Generative AI Gateway Configuration
- Starting the Gateway
- 3. LiteLLM Fallback
- 4. LiteLLM Load Balancing
- 5. LiteLLM Consumer/Quota Isolation
- Cleanup
- 1. Stop the Gateway
- Stop the LiteLLM gateway if still running
- Press Ctrl+C in the terminal running the gateway
- 2. AWS CloudWatch Logs
- Legal Disclaimers and Risk Assessment
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies (uv will create virtual environment automatically)

> uv sync # This

### Technology and requirements: Install dependencies (uv will create virtual environment automatically)

> uv sync # This

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 85,202 |
| Shell | 1,968 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, litellm, openai

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 2
- Last updated: 2026-09-21T10:51:32Z
- Last pushed: 2026-10-01T02:47:29Z
- Topics: aws-account-sharding, bedrock-cross-region-inference, fallback, genai-resilience, litellm-ai-gateway, load-balancing, quotable-api, throttling

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-resilient-llm-inference)
- [README](https://github.com/aws-samples/sample-resilient-llm-inference/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-resilient-llm-inference/issues)
- [Releases](https://github.com/aws-samples/sample-resilient-llm-inference/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
