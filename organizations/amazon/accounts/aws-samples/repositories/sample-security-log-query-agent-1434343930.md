# aws-samples/sample-security-log-query-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-security-log-query-agent](https://github.com/aws-samples/sample-security-log-query-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-security-log-query-agent/blob/main/README.md)
- README blob SHA: 263155920b2eabfa1bdaa837d7f18969a53bbdfd
- README bytes captured: 8656
- README truncated at capture limit: False
- Repository ID: 1434343930
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Natural-language security-log query agent over a centralized log archive using Amazon Bedrock and Amazon Athena (AWS sample / Prescriptive Guidance reference implementation).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:10:00+00:00

### Short excerpt (up to 300 words)

> Node 20+, AWS CDK Analyst question: "Which source npm ci npm run Analyst v v +--> Node 20+, AWS CDK Query a centralized security

### README headings

- Sample: Security Log Query Agent
- What it does
- Four log sources, queryable out of the box
- Architecture (at a glance)
- Three enforcement layers
- Model-agnostic by design
- Commercial mainline + GovCloud / IL5 variant
- Quickstart
- Both stacks are synthesized on every command, so pass the full context each time.
- 1) Grants in the Log Archive account (Glue DB/tables + catalog resource policy)
- 2) Add the two emitted statements (AddToCentralLogBucketPolicy,
- AddToCentralLogKmsKeyPolicy) to the LZA-managed central-log bucket + KMS
- key policies IN THE LZA CONFIG, then run the LZA pipeline so the grants
- apply (see docs/DEPLOYMENT.md -- attaching them out of band gets reverted).
- 3) The app itself in the query account (packages the Lambda dependencies
- during synth)
- Prerequisites (summary)
- Repository layout
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Prerequisites (summary)

> Node 20+, AWS CDK

### Features and capabilities: What it does

> Analyst question: "Which source

### Getting started and usage: Quickstart

> npm ci npm run

### Architecture and design: Architecture (at a glance)

> Analyst v v +-->

### Technology and requirements: Prerequisites (summary)

> Node 20+, AWS CDK

### Limitations and security: Sample: Security Log Query Agent

> Query a centralized security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 62,216 |
| Python | 37,964 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- tests/requirements.txt (capture: captured) — dependency clues: pytest, sqlglot
- lambda/api-handler/requirements.txt (capture: captured) — dependency clues: sqlglot
- lambda/authorizer/requirements.txt (capture: captured) — dependency clues: PyJWT, cryptography

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-09T21:15:28Z
- Last pushed: 2026-11-09T21:15:22Z
- Topics: amazon-athena, amazon-bedrock, aws-samples, cdk, gen-ai, security

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-security-log-query-agent)
- [README](https://github.com/aws-samples/sample-security-log-query-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-security-log-query-agent/issues)
- [Releases](https://github.com/aws-samples/sample-security-log-query-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
