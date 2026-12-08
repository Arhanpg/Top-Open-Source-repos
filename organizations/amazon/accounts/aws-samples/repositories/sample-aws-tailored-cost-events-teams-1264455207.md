# aws-samples/sample-aws-tailored-cost-events-teams

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-tailored-cost-events-teams](https://github.com/aws-samples/sample-aws-tailored-cost-events-teams)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-tailored-cost-events-teams/blob/main/README.md)
- README blob SHA: c3d0296ce7236e5e30769a6445d52fb49ade874e
- README bytes captured: 56655
- README truncated at capture limit: False
- Repository ID: 1264455207
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Route AWS cost/FinOps events (Cost Anomaly Detection, Budgets, Cost Optimization Hub, Trusted Advisor) from an organization's payer account to the right Microsoft Teams channel based on account tags, with 1-click actionable deep links into the linked account (not the payer).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:12:47+00:00

### Short excerpt (up to 300 words)

> Four AWS cost signals ┌─────────────────────────── Payer account ─────────────────────────────────┐ Lambda execution role (least

### README headings

- cost-events-to-teams
- Why this exists (differentiation vs. existing OSS)
- Contents
- Architecture
- Data flow in detail
- Actionable deep links
- How it works
- Features
- Event sources wired in
- Repository layout
- Configuration & deployment (start here)
- Step 1 — Deploy the Terraform stack
- Review the plan (optional but recommended)
- Apply
- Step 2 — Create the Teams Workflows webhook
- Step 3 — Store the webhook URL in SSM Parameter Store
- Step 4 — Configure routing (tags → channels)
- in a .tfvars file or -var 'routing_seed=...'
- Step 5 — Wire each event source
- Step 6 — Send a test event
- also available: budget_threshold
- Step 7 — Verify delivery
- Variables
- Wiring AWS Budgets to the topic
- Adding workload-owner channels
- Teardown
- Local UAT with the simulator
- fire any fixture through the full Lambda pipeline
- render
- render a single local JSON file, no AWS call

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Four AWS cost signals

### Architecture and design: Architecture

> ┌─────────────────────────── Payer account ─────────────────────────────────┐

### Limitations and security: Security + IAM

> Lambda execution role (least

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 149,857 |
| HCL | 34,324 |
| Shell | 2,178 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-10T18:06:45Z
- Last pushed: 2026-08-05T04:27:26Z
- Topics: aws-budgets, aws-cost-explorer, event-driven, finops, microsoft-teams

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-tailored-cost-events-teams)
- [README](https://github.com/aws-samples/sample-aws-tailored-cost-events-teams/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-tailored-cost-events-teams/issues)
- [Releases](https://github.com/aws-samples/sample-aws-tailored-cost-events-teams/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
