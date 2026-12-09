# aws-samples/sample-computer-use-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-computer-use-agents](https://github.com/aws-samples/sample-computer-use-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-computer-use-agents/blob/main/README.md)
- README blob SHA: 1f0175aa10a7814743dd28f53d38549d2f5a6d24
- README bytes captured: 12220
- README truncated at capture limit: False
- Repository ID: 1400321583
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Agents that operate software built for humans, i.e., browsers, desktops, and applications, by combining LLM reasoning with visual understanding and simulated input. The agent acts as a proxy that performs actions the way a person would.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:24:48+00:00

### Short excerpt (up to 300 words)

> **Prerequisites:** Python 3.10+ An 1. **Receives a query**: pip install -r requirements.txt See CONTRIBUTING for more

### README headings

- Computer-Use Agents
- Table of Contents
- Quick Start
- Create and activate virtual environment
- Install dependencies, then the Chromium binary for Playwright
- Point the sample at your AWS profile and region (loaded by shared/model.py)
- Edit .env: set AWS_PROFILE and AWS_REGION. Optionally pin a model with STRANDS_MODEL_ID.
- Local browser (start here — most self-contained)
- Managed browser in AWS (needs AgentCore Browser IAM permissions)
- Full desktop control (needs Tesseract + screen-recording permission)
- Optional: run any/all use cases from one menu
- Local Browser Agent
- How It Works
- Driving the Browser
- Other Browser Use Cases
- Managed Browser Agent
- Desktop Agent
- AWS Implementation Patterns
- Reference
- The series
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> **Prerequisites:** Python 3.10+ An

### Architecture and design: How It Works

> 1. **Receives a query**:

### Technology and requirements: Install dependencies, then the Chromium binary for Playwright

> pip install -r requirements.txt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 58,926 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, nest-asyncio, playwright, python-dotenv, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-11T07:06:50Z
- Last pushed: 2026-10-02T12:42:45Z
- Topics: agentic-ai, agentic-ai-patterns-labs, apg, patterns

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-computer-use-agents)
- [README](https://github.com/aws-samples/sample-computer-use-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-computer-use-agents/issues)
- [Releases](https://github.com/aws-samples/sample-computer-use-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
