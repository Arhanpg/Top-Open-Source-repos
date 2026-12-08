# aws-samples/sample-bedrock-agentcore-multitenant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-agentcore-multitenant](https://github.com/aws-samples/sample-bedrock-agentcore-multitenant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-agentcore-multitenant/blob/main/README.md)
- README blob SHA: ce5181507a4286b7ca863a4d09950ee42a800248
- README bytes captured: 16326
- README truncated at capture limit: False
- Repository ID: 1140209168
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:33:36+00:00

### Short excerpt (up to 300 words)

> In this tutorial, you When you build a Tenant isolation at the

### README headings

- Securing multi-tenant architectures for agentic AI on AWS
- The challenge: one application, many tenants
- How identity propagates through the stack
- Tenant and user data isolation at the data layer
- Unstructured data: metadata filtering
- Structured data: Row-Level Security
- Tutorial 1: multi-tenant RAG with metadata filtering
- Architecture
- How it works
- Query-time filtering
- Extract tier from cognito:groups claim
- Build metadata filter
- Call retrieve with filtering
- Example: same query, different results
- Tutorial 2: multi-tenant database with Row-Level Security
- Architecture
- How it works
- Database schema with RLS
- Use non-superuser database accounts
- Example: tenant-isolated claims
- Tutorial 3: enterprise demo application
- Architecture
- Invoking AgentCore with OAuth tokens
- Direct HTTPS call with OAuth token
- Security best practices
- Defense in depth
- Key considerations
- Conclusion
- Get started
- Additional resources

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Tutorial 1: multi-tenant RAG with metadata filtering

> In this tutorial, you

### Architecture and design: Securing multi-tenant architectures for agentic AI on AWS

> When you build a

### Limitations and security: Structured data: Row-Level Security

> Tenant isolation at the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 92,230 |
| Jupyter Notebook | 86,241 |
| TypeScript | 23,745 |
| Shell | 6,795 |
| HTML | 448 |
| JavaScript | 289 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- notebooks/01-unstructured-multitenant-rag/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, pyyaml, strands-agents, strands-agents-tools
- notebooks/02-structured-multitenant-rls/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, psycopg2-binary, pyyaml, strands-agents, strands-agents-tools
- notebooks/03-enterprise-orchestration/backend/requirements.txt (capture: captured) — dependency clues: Flask, PyJWT, boto3, flask-cors, python-dotenv, requests
- notebooks/03-enterprise-orchestration/frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/chat-components, @cloudscape-design/components, @cloudscape-design/global-styles, @types/react, @types/react-dom, axios, react, react-dom, react-markdown, react-scripts, remark-gfm

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 2
- Last updated: 2026-09-05T03:12:55Z
- Last pushed: 2026-11-13T20:15:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-agentcore-multitenant)
- [README](https://github.com/aws-samples/sample-bedrock-agentcore-multitenant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-agentcore-multitenant/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-agentcore-multitenant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
