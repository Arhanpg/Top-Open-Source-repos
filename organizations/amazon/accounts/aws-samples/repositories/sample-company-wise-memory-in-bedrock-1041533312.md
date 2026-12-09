# aws-samples/sample-company-wise-memory-in-bedrock

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-company-wise-memory-in-bedrock](https://github.com/aws-samples/sample-company-wise-memory-in-bedrock)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-company-wise-memory-in-bedrock/blob/main/README.md)
- README blob SHA: 69b0d80b94455c314ddcd0c8c9ab04055b7cfd75
- README bytes captured: 7945
- README truncated at capture limit: False
- Repository ID: 1041533312
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:22:48+00:00

### Short excerpt (up to 300 words)

> **Entity Extraction**: Automatically extracts Memory Management from src.services.memory_management Python (only test on See CONTRIBUTING for more

### README headings

- Company-wise Memory in Bedrock
- Architecture
- Features
- Requirements
- Quick Start
- 1. AWS Infrastructure Setup
- Create Amazon Neptune Cluster
- Create Amazon OpenSearch Serverless Collection
- 2. Environment Setup
- Edit .env with your actual endpoints and settings
- Usage
- MCP Server
- More examples
- Initialize service
- Add memory from conversation
- Add memory with custom timestamp
- Search memories
- Delete memory
- Expiration period is configured in .env (MEMORY_DEFAULT_EXPIRATION_DAYS=30)
- Cleanup for specific user
- # Cleanup expired memories for all users
- deleted_count = memory_service.cleanup_expired_memories()
- print(f"Cleaned up {deleted_count} expired memories")
- Clear Neptune's Nodes and Edges
- Clear OpenSearch indices and all data
- API Reference
- MemoryManagementService
- Add memories from conversation
- Search memories (hybrid: graph + vector + rerank)
- Delete specific memory

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Entity Extraction**: Automatically extracts

### Getting started and usage: More examples

> Memory Management from src.services.memory_management

### Technology and requirements: Requirements

> Python (only test on

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 119,339 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, botocore, fastmcp, gremlinpython, numpy, opensearch-py, pandas, requests-aws4auth

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-04-22T18:10:00Z
- Last pushed: 2026-03-16T15:16:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-company-wise-memory-in-bedrock)
- [README](https://github.com/aws-samples/sample-company-wise-memory-in-bedrock/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-company-wise-memory-in-bedrock/issues)
- [Releases](https://github.com/aws-samples/sample-company-wise-memory-in-bedrock/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
