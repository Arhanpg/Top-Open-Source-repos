# aws-samples/sample-bedrock-agentcore-async-stepfunctions

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-agentcore-async-stepfunctions](https://github.com/aws-samples/sample-bedrock-agentcore-async-stepfunctions)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-agentcore-async-stepfunctions/blob/main/README.md)
- README blob SHA: c6d46484a498fbca0688a8c7199ac20db05c1417
- README bytes captured: 21231
- README truncated at capture limit: False
- Repository ID: 1326798834
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:29:36+00:00

### Short excerpt (up to 300 words)

> **Why does strategy A AWS CLI, **AWS SAM

### README headings

- Document Pipeline with Bedrock AgentCore
- Strategy A — Lambda + `waitForTaskToken` (asynchronous)
- Strategy B — direct call from Step Functions (synchronous)
- Strategy C — Lambda durable function (asynchronous, orchestration-as-code)
- Comparison
- How to prove the Lambda was NOT blocked (strategy A)
- Quick way — `evidence-async.sh` (automated)
- Manual way — the same data in 3 places
- 1. Step Functions events (Event view / Table view)
- 2. Real Lambda duration (CloudWatch / REPORT log)
- 3. AgentCore runtime logs (the proof from the agent side)
- Project structure
- Prerequisites
- Automated deploy / teardown (recommended)
- Deploy — step by step (manual)
- 1. Deploy the agent to AgentCore (generates the runtime ARN)
- note the Agent Runtime ARN at the end of the output
- 2. Deploy the pipelines (SAM), passing the agent ARN
- 3. Connect the callback (once — needed for strategies A and C)
- Run the demo
- Observability
- Design notes

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Design notes

> **Why does strategy A

### Technology and requirements: Prerequisites

> AWS CLI, **AWS SAM

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 24,718 |
| JavaScript | 13,179 |
| Python | 7,552 |
| Dockerfile | 527 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agentcore/Dockerfile (capture: captured)
- agentcore/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents
- functions/durable_pipeline/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws/durable-execution-sdk-js, esbuild
- functions/validate_dispatcher/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, esbuild

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-10-13T20:20:42Z
- Last pushed: 2026-08-21T12:51:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-agentcore-async-stepfunctions)
- [README](https://github.com/aws-samples/sample-bedrock-agentcore-async-stepfunctions/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-agentcore-async-stepfunctions/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-agentcore-async-stepfunctions/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
