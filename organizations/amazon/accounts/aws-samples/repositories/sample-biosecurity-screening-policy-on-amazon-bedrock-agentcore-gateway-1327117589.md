# aws-samples/sample-biosecurity-screening-policy-on-amazon-bedrock-agentcore-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-biosecurity-screening-policy-on-amazon-bedrock-agentcore-gateway](https://github.com/aws-samples/sample-biosecurity-screening-policy-on-amazon-bedrock-agentcore-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-biosecurity-screening-policy-on-amazon-bedrock-agentcore-gateway/blob/main/README.md)
- README blob SHA: aeea62c6b6d13a07866d03421166bcc679910a78
- README bytes captured: 36052
- README truncated at capture limit: False
- Repository ID: 1327117589
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:00:01+00:00

### Short excerpt (up to 300 words)

> make sync make prepare-foldseek-structures sequenceDiagram participant Client as uv (brew install uv)

### README headings

- Policy in Amazon Bedrock AgentCore for Biosafety Screening
- Background
- Quick Start
- Architecture
- Prerequisites
- Deploy
- 1. Prepare the Foldseek structure database
- 2. Deploy the CDK stacks
- Testing
- or: --gateway-stack MyResearchGatewayStack --gateway-region us-west-2
- Tracing and logging
- Authentication
- Invoke the PMC Search Tool
- Implementation and component testing
- `BiosafetyStack`
- `ResearchGatewayStack`
- Invoke components directly
- Test the ESMC container locally
- Tool Reference
- `search_pmc`
- `search_uniprot`
- `ordering_tool`
- Biosafety Screening
- MMseqs2 Sequence Alignment
- ESMC-600M Embedding Similarity
- Foldseek Structural Homology
- Combined Result
- Thresholds
- Configuration
- Project Structure

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> make sync make prepare-foldseek-structures

### Architecture and design: Architecture

> sequenceDiagram participant Client as

### Technology and requirements: Prerequisites

> uv (brew install uv)

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 262,289 |
| Dockerfile | 6,406 |
| Makefile | 1,419 |
| Shell | 749 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-bedrock-agentcore-alpha, aws-cdk.aws-lambda-python-alpha, boto3, constructs, defusedxml, httpx, numpy
- deploy/containers/esmc/Dockerfile (capture: captured)
- deploy/containers/foldseek/Dockerfile (capture: captured)
- deploy/containers/mmseqs2/Dockerfile (capture: captured)
- deploy/layers/embedding/requirements.txt (capture: captured) — dependency clues: numpy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-08-29T14:20:07Z
- Last pushed: 2026-11-04T04:13:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-biosecurity-screening-policy-on-amazon-bedrock-agentcore-gateway)
- [README](https://github.com/aws-samples/sample-biosecurity-screening-policy-on-amazon-bedrock-agentcore-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-biosecurity-screening-policy-on-amazon-bedrock-agentcore-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-biosecurity-screening-policy-on-amazon-bedrock-agentcore-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
