# aws-samples/sample-defense-in-depth-rai-multi-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-defense-in-depth-rai-multi-agent](https://github.com/aws-samples/sample-defense-in-depth-rai-multi-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-defense-in-depth-rai-multi-agent/blob/main/README.md)
- README blob SHA: cf2779c8163fdd19011e94db77d52338decc6001
- README bytes captured: 13664
- README truncated at capture limit: False
- Repository ID: 1257058642
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:05:37+00:00

### Short excerpt (up to 300 words)

> cd infrastructure npm install AWS CLI v2 (required See SECURITY.md for details

### README headings

- Defense-in-Depth Responsible AI for Multi-Agent Collaboration
- Architecture
- What Gets Deployed
- Deploy
- Quick start
- Or use the setup script
- Prerequisites
- Project Structure
- Key Innovation: Inter-Agent Governance
- RAI Dimensions Covered
- End-to-End Verification
- Layer 1: Bedrock Guardrails
- Harmful content → BLOCKED
- → GUARDRAIL_INTERVENED
- Safe content → ALLOWED
- → NONE
- PII (SSN) → BLOCKED
- → GUARDRAIL_INTERVENED
- Financial advice → BLOCKED
- → GUARDRAIL_INTERVENED
- Prompt injection → BLOCKED
- → GUARDRAIL_INTERVENED
- Layer 3: Delegation Governance — Trust Transitivity
- Supervisor CAN delegate → APPROVED with scoped permissions
- → {"status": "APPROVED", "effective_permissions": {"researcher": {"allowed_actions": ["get_account_info", "get_billing_history", "get_interaction_history"]}, "resolver": {"allowed_actions": ["process_refund", "create_support_ticket", "update_account_status"], "max_refund": 100}}}
- Researcher CANNOT delegate → DENIED (trust transitivity enforced)
- → {"status": "DENIED", "errors": ["Agent 'researcher' is not authorized to delegate"]}
- Exceed max_actions → DENIED
- → {"status": "DENIED", "errors": ["max_actions (99) exceeds limit (10)"]}
- Layer 3: Step Functions Orchestration (Full Chain)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> cd infrastructure npm install

### Technology and requirements: Prerequisites

> AWS CLI v2 (required

### Limitations and security: Security

> See SECURITY.md for details

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 62,892 |
| TypeScript | 42,265 |
| Makefile | 7,219 |
| Shell | 3,552 |
| Dockerfile | 1,548 |
| JavaScript | 840 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, strands-agents
- infrastructure/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/aws-bedrock-alpha, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- agents/researcher/Dockerfile (capture: captured)
- agents/researcher/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, strands-agents
- agents/resolver/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-08-06T08:04:13Z
- Last pushed: 2026-10-30T16:56:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-defense-in-depth-rai-multi-agent)
- [README](https://github.com/aws-samples/sample-defense-in-depth-rai-multi-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-defense-in-depth-rai-multi-agent/issues)
- [Releases](https://github.com/aws-samples/sample-defense-in-depth-rai-multi-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
