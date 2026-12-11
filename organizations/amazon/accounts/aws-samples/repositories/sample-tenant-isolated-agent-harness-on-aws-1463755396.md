# aws-samples/sample-tenant-isolated-agent-harness-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-tenant-isolated-agent-harness-on-aws](https://github.com/aws-samples/sample-tenant-isolated-agent-harness-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-tenant-isolated-agent-harness-on-aws/blob/main/README.md)
- README blob SHA: 3d129197f883e89c28f658046a3989a2f06fc0a7
- README bytes captured: 23087
- README truncated at capture limit: False
- Repository ID: 1463755396
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A multi-tenant AI agent sample on AWS that splits the harness to reduce cost and enforce tenant isolation: the shared agent loop runs on AWS Lambda, and only per-tenant data access and code execution use Amazon Bedrock AgentCore, instead of running the whole harness on AgentCore. Tenants are isolated with attribute-based access control (ABAC).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:50:10+00:00

### Short excerpt (up to 300 words)

> Python 3.13 or later See CONTRIBUTING for how

### README headings

- Split agent harness with tenant isolation
- How the code maps to the architecture
- Repository layout
- Prerequisites
- Build and test
- Cost
- Deploy
- Try it
- A user for the tenant. custom:tenant_id is set by an admin and is not writable by users.
- Demo data: a job in the tenant's partition and the sample upload in its uploads prefix, written as
- the demo operator role. The subshell keeps the role's credentials out of your own shell.
- A turn: queued, then processed by the shared worker.
- Demo
- Troubleshooting
- Clean-up
- Known limitations
- Status
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Python 3.13 or later

### Limitations and security: Security

> See CONTRIBUTING for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 387,284 |
| Shell | 9,838 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-23T00:38:12Z
- Last pushed: 2026-11-22T13:16:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-tenant-isolated-agent-harness-on-aws)
- [README](https://github.com/aws-samples/sample-tenant-isolated-agent-harness-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-tenant-isolated-agent-harness-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-tenant-isolated-agent-harness-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
