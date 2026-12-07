# awslabs/security-architect-agent

- Company: Amazon
- GitHub account: [https://github.com/awslabs](https://github.com/awslabs)
- Mapping status: official-directory-listed
- Repository: [awslabs/security-architect-agent](https://github.com/awslabs/security-architect-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/awslabs/security-architect-agent/blob/main/README.md)
- README blob SHA: 8bb20dd748e19648a52991a3c1ee2e3082064001
- README bytes captured: 86646
- README truncated at capture limit: False
- Repository ID: 1447418415
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Security Architect Agent for AWS (SA3) is an agentic capability that helps you design multi-account security architecture aligned with AWS Security Reference Architecture (AWS SRA). In your IDE, it turns your security intent into a recommended architecture and structured implementation plan tailored to your AWS environment and requirements.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T01:10:10+00:00

### Short excerpt (up to 300 words)

> Install from a release **uv.** The server is Security Architect Agent for

### README headings

- Security Architect Agent for AWS
- What you get, and what it takes
- Install
- Prerequisites
- Install the server
- Networks that re-sign TLS
- Register it with your client
- Environment
- Get the templates and corpus
- Linux
- macOS
- Linux and macOS: entries under the three directories that SHA256SUMS does not list
- Windows (PowerShell). -ne compares case-insensitively: Get-FileHash returns uppercase hex.
- Set up in AWS
- Choose where to run from
- 1. The operator role
- 2. The assessment role
- Check both. The first should list the service principal, the second should say ENABLED.
- 3. A local profile
- What `AccessDenied` means
- 4. The knowledge base (Tier 2)
- Uploading the corpus
- The guardrail
- Text the agent reads is labelled as data
- Approving writes
- Supported clients
- Uploading your own documents
- Using it
- What lands on your machine
- Updating

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install the server

> Install from a release

### Technology and requirements: Prerequisites

> **uv.** The server is

### Limitations and security: Security Architect Agent for AWS

> Security Architect Agent for

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 8,041,067 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- packages/sra-agent-core/pyproject.toml (capture: captured) — dependency clues: boto3, jsonschema, moto, packaging, pytest, pytest-cov, setuptools, strands-agents, typing_extensions
- packages/sra-agent-core/setup.py (capture: captured)
- packages/sra-agent-mcp/pyproject.toml (capture: captured) — dependency clues: anyio, boto3, botocore, mcp, packaging, pydantic, pytest, pytest-cov, setuptools, sra-agent-core
- packages/sra-agent-mcp/setup.py (capture: captured)
- corpus/rag/sra-solutions/account/account_alternate_contacts/lambda/src/requirements.txt (capture: captured) — dependency clues: crhelper
- corpus/rag/sra-solutions/ami_bakery/ami_bakery_org/lambda/src/requirements.txt (capture: captured) — dependency clues: crhelper

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 8
- Forks at capture: 0
- Last updated: 2026-12-04T16:01:01Z
- Last pushed: 2026-11-25T20:41:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/awslabs/security-architect-agent)
- [README](https://github.com/awslabs/security-architect-agent/blob/main/README.md)
- [Issues](https://github.com/awslabs/security-architect-agent/issues)
- [Releases](https://github.com/awslabs/security-architect-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
