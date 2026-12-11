# aws-samples/sample-tool-based-agents-servers

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-tool-based-agents-servers](https://github.com/aws-samples/sample-tool-based-agents-servers)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-tool-based-agents-servers/blob/main/README.md)
- README blob SHA: 6f2781a79d192a021bb8b6151adccf26e7196d76
- README bytes captured: 14738
- README truncated at capture limit: False
- Repository ID: 1400314467
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Agents that delegate tool execution to an external server with its own runtime, gaining isolation, independent scaling, and specialized reasoning instead of running every tool inline.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:03:46+00:00

### Short excerpt (up to 300 words)

> **Prerequisites:** Python 3.10+ An 1. **Receives query**: A pip install -r requirements.txt See CONTRIBUTING for more

### README headings

- Tool-Based Agents for Servers
- Table of Contents
- Quick Start
- Create and activate virtual environment
- Install dependencies
- Point the sample at your AWS profile and region (loaded by shared/model.py)
- Edit .env: set AWS_PROFILE and AWS_REGION. Optionally pin a model with STRANDS_MODEL_ID.
- --- Calculator server (two terminals) ---
- Terminal 1: start the calculator MCP server (port 8000)
- Terminal 2: connect an agent to it
- --- Intelligent server (two terminals) ---
- Terminal 1: start the analysis server with its own subagent (port 8001)
- Terminal 2: point the same client at port 8001
- --- Published server over stdio (single terminal, needs uvx) ---
- MCP Server and Client
- How It Works
- Creating an MCP Server
- Connecting an Agent
- Using Published Servers
- Managed approach: pass the client itself as a tool; Strands handles the lifecycle
- Transport Options
- Intelligent Tool Server
- Why Not Just Add More Tools?
- A Server with Its Own Subagent
- Internal tools — only the server's subagent uses these
- The server's internal agent: domain expertise + specialized tools
- The only tool exposed to clients — it hides all of the above
- AWS Implementation Patterns
- Reference
- The series

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> **Prerequisites:** Python 3.10+ An

### Architecture and design: How It Works

> 1. **Receives query**: A

### Technology and requirements: Install dependencies

> pip install -r requirements.txt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 37,795 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: mcp, python-dotenv, strands-agents, uv

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-11T07:16:21Z
- Last pushed: 2026-10-20T22:44:31Z
- Topics: agentic-ai, agentic-ai-patterns-labs, apg, patterns

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-tool-based-agents-servers)
- [README](https://github.com/aws-samples/sample-tool-based-agents-servers/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-tool-based-agents-servers/issues)
- [Releases](https://github.com/aws-samples/sample-tool-based-agents-servers/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
