# aws-samples/sample-agentic-connect-experience

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-connect-experience](https://github.com/aws-samples/sample-agentic-connect-experience)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-connect-experience/blob/main/README.md)
- README blob SHA: 4312b6df127e4296e28c1d569d389ecca0ed4bb1
- README bytes captured: 24275
- README truncated at capture limit: False
- Repository ID: 1284157294
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reusable CDK construct — ConnectPattern — for building agentic Amazon Connect experiences with knowledge-base retrieval, MCP tool calling via Bedrock AgentCore Gateways, dynamic multi-language voice, and both inbound and campaign-style outbound flows.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:02:22+00:00

### Short excerpt (up to 300 words)

> The diagram below traces Python 3.14 AWS CDK

### README headings

- Agentic Connect Experience
- Table of Contents
- What the pattern does
- How a contact flows through the components
- Highlighted features
- [Deepgram](https://deepgram.com/) and [ElevenLabs](https://elevenlabs.io/) voice integration
- Multi-language support via Connect Data Tables
- Automatic country-code extraction with fallback
- Multiple AI agents with knowledge base and MCP tools
- Repository layout
- Sample stack walkthrough
- Configuration
- Resources created
- Prerequisites
- Deploy
- On first deploy, if the LexV2Bots SLR doesn't already exist in the account,
- temporarily flip lex_bot.create_service_linked_role=True in connect_stack.py.
- Cleanup
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How a contact flows through the components

> The diagram below traces

### Technology and requirements: Prerequisites

> Python 3.14 AWS CDK

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 72,365 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-lambda-python-alpha, boto3, cdk-nag, constructs
- connect_pattern/assets/func_extract_country_code/requirements.txt (capture: captured) — dependency clues: phonenumbers

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 2
- Last updated: 2026-09-28T15:21:45Z
- Last pushed: 2026-08-09T08:42:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-connect-experience)
- [README](https://github.com/aws-samples/sample-agentic-connect-experience/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-connect-experience/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-connect-experience/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
