# aws-samples/sample-self-governing-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-self-governing-agent](https://github.com/aws-samples/sample-self-governing-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-self-governing-agent/blob/main/README.md)
- README blob SHA: 3fb8bc3b7bc6fbb59d6f9da05a182abe9361a51a
- README bytes captured: 15033
- README truncated at capture limit: False
- Repository ID: 1394430228
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:13:36+00:00

### Short excerpt (up to 300 words)

> python -m venv .venv **Telemetry is in DynamoDB,

### README headings

- Self-Governing AI Agent with Adaptive Resource Limits
- The four layers
- Project structure
- Two deliberate departures from the obvious design
- Quick start
- Deployment
- 1. Tables + interceptor Lambda
- 2. Agent and gateway (phase 1)
- 3. Policies + interceptor wiring, in LOG_ONLY (phase 2)
- 4. Verify in CloudWatch that task_tier is present in claims, then enforce.
- --policy-engine-arn is REQUIRED here: it promotes the engine created in
- step 3 rather than creating a second one. Engine names are immutable and
- unique per account, so the creation path would fail or orphan the first.
- Teardown
- Configuration
- Watch this metric pair
- Known limits
- Services used
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> python -m venv .venv

### Architecture and design: Two deliberate departures from the obvious design

> **Telemetry is in DynamoDB,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 65,070 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, cedarpy, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-29T06:37:50Z
- Last pushed: 2026-09-29T06:01:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-self-governing-agent)
- [README](https://github.com/aws-samples/sample-self-governing-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-self-governing-agent/issues)
- [Releases](https://github.com/aws-samples/sample-self-governing-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
