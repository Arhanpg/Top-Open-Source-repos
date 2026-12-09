# aws-samples/sample-knowledgeforge

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-knowledgeforge](https://github.com/aws-samples/sample-knowledgeforge)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-knowledgeforge/blob/main/README.md)
- README blob SHA: d18dc482f51c91c314a32a225aa1efd35a729a83
- README bytes captured: 7218
- README truncated at capture limit: False
- Repository ID: 1308378069
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

KnowledgeForge - AI-powered knowledge base lifecycle platform for IT Service Management. It mines resolved incident tickets into new Knowledge Base and Root Cause Analysis articles and curates existing ones by classifying, deduplicating, quality-scoring, and enriching them with an LLM before routing to Jira Service Management for review.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:29:16+00:00

### Short excerpt (up to 300 words)

> **AI/ML** - Amazon Bedrock

### README headings

- KnowledgeForge
- The closed loop
- Content Synthesis (upstream)
- Content Pipeline (downstream)
- Multi-tenant isolation
- Repository layout
- Tech stack

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Tech stack

> **AI/ML** - Amazon Bedrock

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 384,666 |
| TypeScript | 141,511 |
| JavaScript | 10,757 |
| Dockerfile | 513 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- content-pipeline/docforge-cdk-constructs/package.json (capture: captured) — dependency clues: @types/jest, @types/js-yaml, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, constructs, eslint, eslint-config-prettier, eslint-plugin-prettier, jest, jest-junit, js-yaml, prettier, ts-jest, ts-node, typescript
- content-pipeline/infra/package.json (capture: captured) — dependency clues: @docforge/cdk-constructs, @types/js-yaml, @types/node, aws-cdk, aws-cdk-lib, constructs, dotenv, js-yaml, ts-node, typescript
- content-synthesis/cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk-lib, constructs, patch-package, source-map-support, ts-node, typescript
- content-synthesis/pipeline/Dockerfile (capture: captured)
- content-synthesis/pipeline/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pyyaml
- content-pipeline/functions/common/requirements.txt (capture: captured) — dependency clues: beautifulsoup4

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-08-31T19:21:25Z
- Last pushed: 2026-08-20T08:43:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-knowledgeforge)
- [README](https://github.com/aws-samples/sample-knowledgeforge/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-knowledgeforge/issues)
- [Releases](https://github.com/aws-samples/sample-knowledgeforge/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
