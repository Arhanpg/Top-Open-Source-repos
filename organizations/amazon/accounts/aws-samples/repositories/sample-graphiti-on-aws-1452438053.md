# aws-samples/sample-graphiti-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-graphiti-on-aws](https://github.com/aws-samples/sample-graphiti-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-graphiti-on-aws/blob/main/README.md)
- README blob SHA: 092c4f25e123527bd9607788f145d7834586f2b2
- README bytes captured: 47400
- README truncated at capture limit: False
- Repository ID: 1452438053
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:12:27+00:00

### Short excerpt (up to 300 words)

> ┌──────────────────────────── VPC (2 AZs) An AWS China account **Network:** Neptune and OpenSearch

### README headings

- Graphiti Agent Memory on AWS China Regions (model-agnostic via LiteLLM)
- Contents
- When to use Graphiti
- Graphiti is a good fit when
- Consider something simpler when
- Architecture
- What changed from the global sample
- Repository layout
- Deploy
- Prerequisites
- Step 1 — Pick your models (`litellm/config.yaml`)
- Step 2 — Put the images into ECR
- 2a. Mirror LiteLLM and the Python base image (run where ghcr.io is reachable).
- USE_SKOPEO=1 copies registry-to-registry without a docker daemon.
- 2b. Build the app image from the mirrored base, using a domestic PyPI mirror
- Building without docker
- Step 3 — Deploy with CDK
- 3a. Bootstrap once per account/region. Run it OUTSIDE infra/: inside infra/ CDK
- synthesizes the app first and fails because the image parameters are missing.
- Use aws://, not aws-cn://, even in China regions.
- 3b. New accounts only: OpenSearch needs its service-linked role before the first
- VPC domain. Otherwise the first deploy fails. "already exists" is fine.
- 3c. Deploy
- Step 4 — Store provider keys and restart LiteLLM
- Step 5 — Smoke test
- Use
- 1. Streamlit chat demo
- 2. MCP server (for Claude Code, Kiro, Cursor, or any MCP client)
- Claude Code
- 3. Python API (embed memory in your own agent)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌──────────────────────────── VPC (2 AZs)

### Technology and requirements: Prerequisites

> An AWS China account

### Limitations and security: Security and compliance

> **Network:** Neptune and OpenSearch

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 69,713 |
| Shell | 5,680 |
| Dockerfile | 970 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, falkordblite, graphiti-core, httpx, litellm, mcp, opensearch-py, pytest, pytest-asyncio, python-dotenv, strands-agents, streamlit
- requirements.txt (capture: captured) — dependency clues: altair, annotated-doc, annotated-types, anyio, attrs, aws-bedrock-token-generator, backoff, boto3, botocore, certifi, cffi, charset-normalizer, click, cryptography, distro, docstring-parser, events, graphiti-core, grpcio, h11

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-10T09:39:29Z
- Last pushed: 2026-11-14T05:57:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-graphiti-on-aws)
- [README](https://github.com/aws-samples/sample-graphiti-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-graphiti-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-graphiti-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
