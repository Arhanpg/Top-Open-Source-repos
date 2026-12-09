# aws-samples/sample-hosting-mcp-server-on-agentcore-runtime

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-hosting-mcp-server-on-agentcore-runtime](https://github.com/aws-samples/sample-hosting-mcp-server-on-agentcore-runtime)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-hosting-mcp-server-on-agentcore-runtime/blob/main/README.md)
- README blob SHA: b4848142cbf492ae7d9869608ce25734e9239557
- README bytes captured: 10709
- README truncated at capture limit: False
- Repository ID: 1213336906
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:32:03+00:00

### Short excerpt (up to 300 words)

> pip3 install bedrock-agentcore bedrock-agentcore-starter-toolkit The server runs on pip3 install bedrock-agentcore bedrock-agentcore-starter-toolkit See CONTRIBUTING for more

### README headings

- Hosting MCP Server on Amazon Bedrock AgentCore Runtime
- Project Structure
- MCP Server
- Tools Available
- Server-Side Optimizations
- 1. Lazy Loading
- 2. Result Streaming via Progress Notifications
- Prerequisites
- Python Virtual Environment Setup
- Create and activate virtual environment
- Install deployment dependencies
- Install test/server dependencies
- AWS Configuration
- Or set AWS_PROFILE / AWS_REGION environment variables
- Deployment
- Deploy Both Servers
- Deploy Individually
- Baseline
- Optimized
- Testing
- 1. Server-Side Optimisation Tests
- Default — tests long_running_analysis (demonstrates streaming)
- Test lazy loading with a lightweight tool
- Test all tools
- Skip cold-start (servers already warm)
- 2. Client-Side Tests
- Client Optimisation
- Prompts for iteration count, runs both modes, prints comparison table
- Server Performance Tests
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install deployment dependencies

> pip3 install bedrock-agentcore bedrock-agentcore-starter-toolkit

### Architecture and design: Architecture

> The server runs on

### Technology and requirements: Install deployment dependencies

> pip3 install bedrock-agentcore bedrock-agentcore-starter-toolkit

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 259,067 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- long-running-mcp/baseline/requirements.txt (capture: captured) — dependency clues: anyio, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, httpx, matplotlib, mcp, memory-profiler, numpy, pandas, psutil, requests, scikit-learn, scipy, seaborn, starlette, tqdm
- long-running-mcp/optimized/requirements.txt (capture: captured) — dependency clues: anyio, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, httpx, matplotlib, mcp, memory-profiler, numpy, pandas, psutil, requests, scikit-learn, scipy, seaborn, starlette, tqdm

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-22T09:04:20Z
- Last pushed: 2026-06-22T09:04:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-hosting-mcp-server-on-agentcore-runtime)
- [README](https://github.com/aws-samples/sample-hosting-mcp-server-on-agentcore-runtime/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-hosting-mcp-server-on-agentcore-runtime/issues)
- [Releases](https://github.com/aws-samples/sample-hosting-mcp-server-on-agentcore-runtime/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
