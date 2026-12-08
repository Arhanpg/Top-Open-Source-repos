# aws-samples/sample-audit-patterns-for-aws-devops-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-audit-patterns-for-aws-devops-agent](https://github.com/aws-samples/sample-audit-patterns-for-aws-devops-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-audit-patterns-for-aws-devops-agent/blob/main/README.md)
- README blob SHA: 12f630926f96fc1e2ec08add98148a232557a704
- README bytes captured: 13250
- README truncated at capture limit: False
- Repository ID: 1372038487
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:51:36+00:00

### Short excerpt (up to 300 words)

> aws.aidevops (lifecycle) ─┬─▶ EventBridge An existing DevOps Agent **Regional / per-account.** DevOps

### README headings

- Audit patterns for AWS DevOps Agent
- Architecture
- Prerequisites
- Deploy
- Verify
- Lifecycle events (Layer 1)
- Journal archive (Layer 2)
- Recommendations (Layer 3) — after a poll runs, or invoke the function manually
- Goals (Layer 3, same poll) — lastSuccessfulTaskId is what dates the advice
- Sample integrations: correlate a change back to its cause
- Human-made changes — [`correlate.py`](correlate/README.md)
- Forward: did anyone act on a recommendation? Config change + CloudTrail attribution.
- Backward: is a new finding a consequence of a prior recommendation on the same
- resource? Ends with the last CloudTrail write event (who changed it, and when).
- Agent-made changes — [`correlate_agent.py`](correlate/README-agent.md)
- What has the agent been approved to do, and did the calls match?
- Who approved the change to this resource?
- One approval, plus the scoped-down credential it minted
- Notes and limitations
- Cleanup
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> aws.aidevops (lifecycle) ─┬─▶ EventBridge

### Technology and requirements: Prerequisites

> An existing DevOps Agent

### Limitations and security: Notes and limitations

> **Regional / per-account.** DevOps

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 180,013 |
| TypeScript | 68,181 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @tsconfig/node24, @types/node, @vitest/coverage-v8, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript, vitest
- correlate/requirements.txt (capture: captured) — dependency clues: boto3
- lambda/journal-archiver/requirements.txt (capture: captured) — dependency clues: boto3
- lambda/recommendations-poll/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-29T15:39:48Z
- Last pushed: 2026-10-21T14:51:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-audit-patterns-for-aws-devops-agent)
- [README](https://github.com/aws-samples/sample-audit-patterns-for-aws-devops-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-audit-patterns-for-aws-devops-agent/issues)
- [Releases](https://github.com/aws-samples/sample-audit-patterns-for-aws-devops-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
