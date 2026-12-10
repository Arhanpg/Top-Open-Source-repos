# aws-samples/sample-quicksight-spice-capacity-optimiser

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-quicksight-spice-capacity-optimiser](https://github.com/aws-samples/sample-quicksight-spice-capacity-optimiser)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-quicksight-spice-capacity-optimiser/blob/main/README.md)
- README blob SHA: 37b8362051e0055fd2acd414c8de6b50676aedca
- README bytes captured: 30151
- README truncated at capture limit: False
- Repository ID: 1435775811
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

QuickSight SPICE Capacity Optimiser identifies and removes unused columns from Amazon QuickSight SPICE datasets to cut storage cost and speed up refreshes. Powered by an Amazon Quick chat agent connected via MCP to an Amazon Bedrock AgentCore Gateway.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:43:49+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────────┐ │ Amazon Quick

### README headings

- QuickSight SPICE Capacity Optimiser
- Architecture
- Tools (exposed via MCP)
- Quick Start
- 1. Deploy infrastructure
- Create an S3 bucket for the Lambda deployment package (one-time). Bucket names are
- global, so include your account id to get one nobody else can have claimed.
- Deploy everything: Lambda + Cognito + DynamoDB + AgentCore Gateway
- Optional: keep a prefix you already use
- 2. Read the Cognito OAuth credentials (one-time)
- The client secret is never printed by CloudFormation; read it from Cognito:
- 3. Create the MCP connector in Amazon Quick Suite
- 4. Create/configure a Quick Chat Agent
- 5. Test it
- Chat Agent Persona
- Persona summary
- Example conversation
- How it works (under the hood)
- Project structure
- Resources created
- Configuration
- Cascading child refresh is opt-in
- Troubleshooting: a dataset looks empty
- Quarantine is opt-in
- Provisions the tracking table and grants the Lambda access to it
- Scheduled runs are opt-in
- A weekly read-only report on two datasets
- Troubleshooting: a dataset looks empty
- Quarantine is opt-in
- Provisions the tracking table and grants the Lambda access to it

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌─────────────────────┐ │ Amazon Quick

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,189,704 |
| Shell | 26,410 |
| TypeScript | 19,254 |
| JavaScript | 329 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, pytest, pytest-cov, pyyaml
- setup.py (capture: captured)
- agentcore_project/spiceoptimisermcp/agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-11-26T11:07:17Z
- Last pushed: 2026-10-27T15:26:08Z
- Topics: aws, quicksight, quicksight-spice

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-quicksight-spice-capacity-optimiser)
- [README](https://github.com/aws-samples/sample-quicksight-spice-capacity-optimiser/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-quicksight-spice-capacity-optimiser/issues)
- [Releases](https://github.com/aws-samples/sample-quicksight-spice-capacity-optimiser/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
