# aws-samples/sample-validate-devops-agent-investigations-with-game-days

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-validate-devops-agent-investigations-with-game-days](https://github.com/aws-samples/sample-validate-devops-agent-investigations-with-game-days)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-validate-devops-agent-investigations-with-game-days/blob/main/README.md)
- README blob SHA: de987488e80f1817550ce551f658a80d782e3c5d
- README bytes captured: 27550
- README truncated at capture limit: False
- Repository ID: 1495752525
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Validate AWS Ops Agent (formerly AWS DevOps Agent) investigations with automated game days: AWS FIS injects faults with a known root cause, and each investigation is scored for root-cause accuracy, time to the first correct finding, mitigation quality and cost. Companion code for the AWS blog series.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-21T01:14:50+00:00

### Short excerpt (up to 300 words)

> 1. An AWS Step A non-production AWS account What we saw in

### README headings

- Validate AWS Ops Agent investigations with game days
- Architecture
- ECS task settings for fault injection
- How the runner works
- How scoring works
- Repository layout
- Scenarios
- Prerequisites
- Deploy
- optional: -c agentSpaceRoleName=<game-day-agent-space-role>   attaches policies/deny_fis_reads.json
- Before round 1
- Run a round
- Part 2: attribution
- Clean up
- What we observed, and known limitations
- Results
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> 1. An AWS Step

### Technology and requirements: Prerequisites

> A non-production AWS account

### Limitations and security: What we observed, and known limitations

> What we saw in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 402,398 |
| Shell | 1,761 |
| Dockerfile | 584 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/requirements.txt (capture: captured) — dependency clues: PyYAML, aws-cdk-lib, constructs
- src/requirements.txt (capture: captured) — dependency clues: boto3
- app/loadgen/Dockerfile (capture: captured)
- app/orders_api/Dockerfile (capture: captured)
- app/reporting_worker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-14T03:30:32Z
- Last pushed: 2026-12-14T03:25:37Z
- Topics: amazon-bedrock, aws-cdk, aws-fis, aws-ops-agent, chaos-engineering, incident-response, sample

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-validate-devops-agent-investigations-with-game-days)
- [README](https://github.com/aws-samples/sample-validate-devops-agent-investigations-with-game-days/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-validate-devops-agent-investigations-with-game-days/issues)
- [Releases](https://github.com/aws-samples/sample-validate-devops-agent-investigations-with-game-days/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
