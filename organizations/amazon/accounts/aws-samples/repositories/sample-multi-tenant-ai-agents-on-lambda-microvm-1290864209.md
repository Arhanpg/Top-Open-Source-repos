# aws-samples/sample-multi-tenant-ai-agents-on-lambda-microvm

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-tenant-ai-agents-on-lambda-microvm](https://github.com/aws-samples/sample-multi-tenant-ai-agents-on-lambda-microvm)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-tenant-ai-agents-on-lambda-microvm/blob/main/README.md)
- README blob SHA: eaea8069ee035b9de97894d66c45413652504c04
- README bytes captured: 13890
- README truncated at capture limit: False
- Repository ID: 1290864209
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-tenant AI agents on AWS Lambda MicroVMs — one Firecracker VM per tenant with near-zero idle cost, snapshot resume, auto lifecycle, and EFS-persisted state.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:01:24+00:00

### Short excerpt (up to 300 words)

> Four commands take you Credentials reach the VM **Region.** Deploy in a

### README headings

- Multi-tenant AI agents on AWS Lambda MicroVMs
- Demo
- Why this project
- Architecture
- Quickstart
- 1. Deploy the whole system (~10 min: CloudFormation + MicroVM image build + connector).
- 2. Register an HTTP-only tenant.
- 3. Chat with it. The first turn cold-starts the tenant's MicroVM (~90s); later turns are warm.
- → cold: True ... then cold: False | reply: 7777   (state survived on EFS)
- 4. Tear it all down (terminates only this stack's VMs, then deletes the stack).
- Repository layout
- Not production-ready
- Requirements
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> Four commands take you

### Architecture and design: Architecture

> Credentials reach the VM

### Technology and requirements: Requirements

> **Region.** Deploy in a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 52,804 |
| Shell | 31,718 |
| JavaScript | 28,784 |
| Dockerfile | 2,729 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/microvm/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 9
- Forks at capture: 2
- Last updated: 2026-10-22T19:50:36Z
- Last pushed: 2026-09-17T09:43:16Z
- Topics: ai-agents, aws-lambda, microvm, multi-tenancy, openclaw, serverless

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-tenant-ai-agents-on-lambda-microvm)
- [README](https://github.com/aws-samples/sample-multi-tenant-ai-agents-on-lambda-microvm/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-tenant-ai-agents-on-lambda-microvm/issues)
- [Releases](https://github.com/aws-samples/sample-multi-tenant-ai-agents-on-lambda-microvm/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
