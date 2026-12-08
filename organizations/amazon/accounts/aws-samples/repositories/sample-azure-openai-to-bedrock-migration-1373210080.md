# aws-samples/sample-azure-openai-to-bedrock-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-azure-openai-to-bedrock-migration](https://github.com/aws-samples/sample-azure-openai-to-bedrock-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-azure-openai-to-bedrock-migration/blob/main/README.md)
- README blob SHA: bc6ef93d6f163e96765cd4e28b9ac8b78389edfb
- README bytes captured: 8128
- README truncated at capture limit: False
- Repository ID: 1373210080
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Azure OpenAI → Amazon Bedrock migration playbook: before/after examples, a code scanner (az2br), and a record/replay parity harness.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:21:36+00:00

### Short excerpt (up to 300 words)

> **Rust (for az2br):** install For responsible disclosure of

### README headings

- Azure OpenAI to Amazon Bedrock Migration Playbook
- Why This Playbook
- Repository Layout
- Quick Start — `az2br scan`
- Build from source (requires Rust)
- Scan your codebase
- Save a Markdown migration report
- CI mode — exits with code 1 if HIGH severity findings exist
- Prerequisites & Setup
- What `az2br` Scans For
- Migration Guides
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites & Setup

> **Rust (for az2br):** install

### Limitations and security: Security

> For responsible disclosure of

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 218,910 |
| Rust | 20,160 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- az2br/Cargo.toml (capture: captured) — dependency clues: anyhow, clap, colored, indicatif, regex, serde, serde_json, walkdir
- harness/requirements.txt (capture: captured) — dependency clues: aws-bedrock-token-generator, boto3, openai, pytest
- migration/04_agents/azure_ai_agent_service/bma_iam_cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-11-09T00:47:57Z
- Last pushed: 2026-10-26T23:43:11Z
- Topics: agents, amazon-bedrock, aws, azure-openai, bedrock-converse, generative-ai, llm, migration, openai, responses-api

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-azure-openai-to-bedrock-migration)
- [README](https://github.com/aws-samples/sample-azure-openai-to-bedrock-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-azure-openai-to-bedrock-migration/issues)
- [Releases](https://github.com/aws-samples/sample-azure-openai-to-bedrock-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
