# aws-samples/sample-agentic-phishing-detection

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-phishing-detection](https://github.com/aws-samples/sample-agentic-phishing-detection)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-phishing-detection/blob/main/README.md)
- README blob SHA: 1899e76ec4767791cf7337f1097ec455e55361b2
- README bytes captured: 29719
- README truncated at capture limit: False
- Repository ID: 1382160268
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-agent phishing URL detection on Amazon Bedrock AgentCore: three specialist agents check the link, the page and its code in parallel, then an orchestrator returns an explained verdict and report. Web console, batch scans and a SigV4 API, deployed with AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:25:11+00:00

### Short excerpt (up to 300 words)

> AWS Agent Registry is **Scan one URL** in You need AWS credentials, 1. **You submit a **Signed access only.** The

### README headings

- Agentic Phishing URL Detection on Amazon Bedrock AgentCore
- Demo
- Measured results
- What it does
- How this differs from third-party URL scanners
- How it works
- Quick start
- Use the API
- Cost
- Configuration
- Security
- Clean up
- a second copy deployed with -c appName=<name>: pass the same flag
- Repository layout
- Documentation
- FAQ
- Why three specialists and an orchestrator?
- Does it visit the page, or click anything?
- What does "Page not observed" mean?
- Why does the verdict appear before the report?
- What is Agent Registry for, and why is it off?
- Can I use other models?
- Does it store my URLs, and for how long?
- Can I keep data in the US only?
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is Agent Registry for, and why is it off?

> AWS Agent Registry is

### Features and capabilities: What it does

> **Scan one URL** in

### Getting started and usage: Quick start

> You need AWS credentials,

### Architecture and design: How it works

> 1. **You submit a

### Limitations and security: Security

> **Signed access only.** The

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,964,998 |
| TypeScript | 515,424 |
| JavaScript | 6,830 |
| CSS | 5,478 |
| Shell | 3,543 |
| Dockerfile | 2,391 |
| HTML | 556 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: phish-agents, phish-backend, phish-contracts, phish-infra
- agents/Dockerfile (capture: captured)
- agents/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, httpx, mcp, phish-contracts, playwright, pydantic, strands-agents
- backend/pyproject.toml (capture: captured) — dependency clues: boto3, idna, phish-contracts, pydantic
- contracts/pyproject.toml (capture: captured) — dependency clues: pydantic
- eval/requirements.txt (capture: captured) — dependency clues: boto3, botocore, colorama, iniconfig, jmespath, packaging, pluggy, pygments, pytest, python-dateutil, s3transfer, six, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2026-11-30T08:05:27Z
- Last pushed: 2026-11-24T19:19:36Z
- Topics: amazon-bedrock, aws-cdk, aws-samples, bedrock-agentcore, generative-ai, multi-agent, phishing-detection, python, security, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-phishing-detection)
- [README](https://github.com/aws-samples/sample-agentic-phishing-detection/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-phishing-detection/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-phishing-detection/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
