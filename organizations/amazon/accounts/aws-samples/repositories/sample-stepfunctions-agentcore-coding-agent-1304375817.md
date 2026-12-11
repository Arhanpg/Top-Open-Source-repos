# aws-samples/sample-stepfunctions-agentcore-coding-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-stepfunctions-agentcore-coding-agent](https://github.com/aws-samples/sample-stepfunctions-agentcore-coding-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-stepfunctions-agentcore-coding-agent/blob/main/README.md)
- README blob SHA: 5014a432d111870660db618ba24f8ca25efa026b
- README bytes captured: 19992
- README truncated at capture limit: False
- Repository ID: 1304375817
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:25:22+00:00

### Short excerpt (up to 300 words)

> Cheapest-first escalation, with the Node.js 24+ and npm. See CONTRIBUTING for more

### README headings

- Autocoding: AWS Step Functions + Amazon Bedrock AgentCore Harness
- Prerequisites
- The design pattern
- Data model
- Repo layout
- Deploy
- Seed the database
- equivalent to: npx tsx scripts/seed.ts --stack MedicalCodingAgentCoreDemo
- The golden walkthrough: testing each routing variation
- Cases J and K: why the second tool exists
- How `score` is defined (read this before tuning thresholds)
- Run one case and check the response
- 1. Look up the record_id for the case you want to run (e.g. case D, "migrane")
- 2. Start an execution with that row's fields as input
- -> returns an executionArn; save it
- 3. Check the response: execution status + output
- 4. Check the response: the persisted row (the source of truth)
- Run all nine cases at once
- Poll until all executions leave RUNNING, then compare against the table above:
- Full result set to diff against the expectations table:
- Inspecting a failed or unexpected route
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: The design pattern

> Cheapest-first escalation, with the

### Technology and requirements: Prerequisites

> Node.js 24+ and npm.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 87,896 |
| Python | 39,293 |
| JavaScript | 477 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cloudformation, @aws-sdk/client-rds-data, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, csv-parse, esbuild, jest, source-map-support, ts-jest, tsx, typescript, yaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-12T15:43:25Z
- Last pushed: 2026-10-17T13:42:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-stepfunctions-agentcore-coding-agent)
- [README](https://github.com/aws-samples/sample-stepfunctions-agentcore-coding-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-stepfunctions-agentcore-coding-agent/issues)
- [Releases](https://github.com/aws-samples/sample-stepfunctions-agentcore-coding-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
