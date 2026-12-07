# aws-samples/sample-agentcore-behavioral-contract-evaluations

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-behavioral-contract-evaluations](https://github.com/aws-samples/sample-agentcore-behavioral-contract-evaluations)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-behavioral-contract-evaluations/blob/main/README.md)
- README blob SHA: eb4e1aa7d55085b2d257c5503b8672465e37049d
- README bytes captured: 21802
- README truncated at capture limit: False
- Repository ID: 1332035737
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Run process-correctness validation as a custom code-based evaluator in Amazon Bedrock AgentCore Evaluations, deterministic behavioral contracts over the OTEL traces agents already emit, with audit evidence records.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:55:58+00:00

### Short excerpt (up to 300 words)

> All commands assume AWS_REGION User ──► Claims Agent AWS account with credentials The evaluator Lambda's role

### README headings

- Behavioral Contract Evaluations for Amazon Bedrock AgentCore
- The case this catches
- Architecture
- What's in the sample
- Prerequisites
- Quickstart
- 1. Deploy the agent
- edit agentcore/aws-targets.json: set your account ID and region
- 2. Deploy the contract evaluator Lambda
- 3. Register the evaluator
- 4. Generate a compliant and a lazy execution
- 5. Run the side-by-side evaluation
- 6. Continuous monitoring (online evaluation)
- 7. Audit records
- audit/PASS/6a5a695903f7e90d....json
- audit/FAIL/6a5a6994734087....json
- Writing contracts
- Constraint reference
- Multiple valid paths: conditional constraints
- When contracts fit — and when to write code instead
- The fast path: generate a contract from a golden session
- 1. Invoke your agent on a golden case, note the session ID
- 2. Wait 2-5 min for CloudWatch ingestion, then:
- One evaluator, many agents
- evaluator/contracts/claims.yaml
- evaluator/contracts/kyc.yaml
- Same contract, different framework
- Adapting to your own agent
- Running the tests
- Costs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quickstart

> All commands assume AWS_REGION

### Architecture and design: Architecture

> User ──► Claims Agent

### Technology and requirements: Prerequisites

> AWS account with credentials

### Limitations and security: Security

> The evaluator Lambda's role

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 88,176 |
| TypeScript | 43,441 |
| Shell | 1,652 |
| JavaScript | 225 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- evaluator/requirements.txt (capture: captured) — dependency clues: pyyaml
- claimsdemo/agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript
- claimsdemo/app/claims_agent/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, strands-agents
- claimsdemo/app/langgraph_claims_agent/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, botocore, langchain, langchain-aws, langgraph, opentelemetry-instrumentation-langchain

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-10-13T18:00:14Z
- Last pushed: 2026-11-24T10:44:38Z
- Topics: agentic, agentic-ai, compliance, regulated

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-behavioral-contract-evaluations)
- [README](https://github.com/aws-samples/sample-agentcore-behavioral-contract-evaluations/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-behavioral-contract-evaluations/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-behavioral-contract-evaluations/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
