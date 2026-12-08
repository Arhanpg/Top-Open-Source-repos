# aws-samples/sample-amazon-connect-service-quota-monitor

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-connect-service-quota-monitor](https://github.com/aws-samples/sample-amazon-connect-service-quota-monitor)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-connect-service-quota-monitor/blob/main/README.md)
- README blob SHA: 15eb344b4ca2804eba47e8f53ee87ba5bdf5efcb
- README bytes captured: 20616
- README truncated at capture limit: False
- Repository ID: 1036951102
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:03:33+00:00

### Short excerpt (up to 300 words)

> Amazon Connect enforces service EventBridge (rate(1 hour)) v You need the Connect The live-refresh module does

### README headings

- Amazon Connect Service Quota Monitor
- What it does
- Two ways to deploy
- Architecture
- Prerequisites
- Deploy with Terraform
- edit terraform.tfvars: set connect_instance_id, notification_email, tags.owner
- This apply is phase 1 of 2 and creates a login gate with no user yet. To
- reach the dashboard, continue to "Dashboard login gate (two-phase apply)" below.
- Phase 2: set cloudfront_domain in terraform.tfvars to that host (no scheme, no trailing slash)
- edit the placeholder password in that command before running it
- Deploy with CloudFormation
- Deploy the monitor + alerts. --email subscribes an address to the alert topic.
- Options: --stack-name NAME, --threshold 1-99, --runtime, --memory,
- --vpc-id vpc-xxxx --subnet-ids subnet-a,subnet-b. Run ./deploy.sh --help.
- Where the reports and dashboard live
- Teardown
- Cost
- Known limitations
- Tuning knobs
- Documentation
- Common issues
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> Amazon Connect enforces service

### Architecture and design: Architecture

> EventBridge (rate(1 hour)) v

### Technology and requirements: Prerequisites

> You need the Connect

### Limitations and security: Known limitations

> The live-refresh module does

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 464,187 |
| HCL | 88,230 |
| Shell | 24,090 |
| JavaScript | 20,882 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 3
- Last updated: 2026-10-21T19:57:13Z
- Last pushed: 2026-10-20T19:38:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-connect-service-quota-monitor)
- [README](https://github.com/aws-samples/sample-amazon-connect-service-quota-monitor/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-connect-service-quota-monitor/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-connect-service-quota-monitor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
