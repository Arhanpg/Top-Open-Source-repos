# aws-samples/ecs-anywhere-load-balancer-integration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ecs-anywhere-load-balancer-integration](https://github.com/aws-samples/ecs-anywhere-load-balancer-integration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/ecs-anywhere-load-balancer-integration/blob/main/README.md)
- README blob SHA: 78fd67551601859250ef6fdbca6ed9f6dcb7b169
- README bytes captured: 4407
- README truncated at capture limit: False
- Repository ID: 712218642
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project demonstrates how to automate the process to detect when the Amazon ECS Anywhere tasks are provisioned/deprovisioned and then automatically register/deregister their external instance IPs and ports to/from the external load balancer e.g. AWS Application Load Balancer.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:17:48+00:00

### Short excerpt (up to 300 words)

> 1. The Amazon EventBridge See CONTRIBUTING for more

### README headings

- Amazon ECS Anywhere Load Balancer Integration
- How it works?
- Setup
- Demo
- Cleanup
- <a id="disclaimer"></a>Disclaimer
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works?

> 1. The Amazon EventBridge

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 9,355 |
| JavaScript | 4,593 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, dotenv, source-map-support, ts-node, typescript
- lib/ip-handler/package.json (capture: captured) — dependency clues: @aws-sdk/client-ecs, @aws-sdk/client-elastic-load-balancing-v2, @aws-sdk/client-ssm, aws-embedded-metrics
- lib/notification/package.json (capture: captured) — dependency clues: @slack/webhook

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2025-08-12T18:50:54Z
- Last pushed: 2025-04-10T02:10:44Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ecs-anywhere-load-balancer-integration)
- [README](https://github.com/aws-samples/ecs-anywhere-load-balancer-integration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/ecs-anywhere-load-balancer-integration/issues)
- [Releases](https://github.com/aws-samples/ecs-anywhere-load-balancer-integration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
