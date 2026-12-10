# aws-samples/sample-obo-flow-poc

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-obo-flow-poc](https://github.com/aws-samples/sample-obo-flow-poc)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-obo-flow-poc/blob/main/README.md)
- README blob SHA: 50344cc9e5be882396b9f785bb6f4be57cfa6a2e
- README bytes captured: 17364
- README truncated at capture limit: False
- Repository ID: 1292662671
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:31:25+00:00

### Short excerpt (up to 300 words)

> User (browser) │ │ Python 3.10+ with existing The two tenant audiences

### README headings

- TravelBot — Multi-Tenant OBO Token Exchange with AgentCore Gateway
- What This Does
- Architecture
- Components
- Okta Configuration
- Three custom authorization servers (Security → API)
- Custom scopes (per tenant auth server)
- Two Okta apps (Applications → Applications → Create App Integration)
- App 1 — TravelBot Agent Client
- App 2 — AgentCore Delegate
- Access policies (per tenant auth server → Access Policies)
- Trusted issuer (per tenant auth server → Trusted Servers)
- Claim mapping notes
- What lives in SSM after Okta setup
- Multi-Tenancy
- Prerequisites
- SSM Parameters
- Run Order
- Activate existing venv
- 1. Create all AWS infrastructure (Lambda, API Gateway, Gateway, credential providers, targets)
- 2. Run the agent
- Cleanup when done
- Files
- Token Structures
- Key Learnings
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> User (browser) │ │

### Technology and requirements: Prerequisites

> Python 3.10+ with existing

### Limitations and security: Three custom authorization servers (Security → API)

> The two tenant audiences

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 70,952 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- travelbot-obo-poc/requirements.txt (capture: captured) — dependency clues: boto3, mcp, requests, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-07-24T21:29:13Z
- Last pushed: 2026-07-07T20:29:12Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-obo-flow-poc)
- [README](https://github.com/aws-samples/sample-obo-flow-poc/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-obo-flow-poc/issues)
- [Releases](https://github.com/aws-samples/sample-obo-flow-poc/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
