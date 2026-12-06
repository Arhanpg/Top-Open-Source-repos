# aws-samples/multi-region-resiliency-reference-implementation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/multi-region-resiliency-reference-implementation](https://github.com/aws-samples/multi-region-resiliency-reference-implementation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/multi-region-resiliency-reference-implementation/blob/main/README.md)
- README blob SHA: 8940e5834381c57928a9368a1242188876c6c811
- README bytes captured: 14099
- README truncated at capture limit: False
- Repository ID: 558458988
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T23:05:20+00:00

### Short excerpt (up to 300 words)

> The solution consist of Software on the machine

### README headings

- Reference for Multi-Region Resiliency for Trade and Settlement Application
- **Introduction**
- **1. Infrastructure**
- **2. Applications**
- **3. Data Generator**
- **4. Dashboard**
- Getting started
- Prerequisites
- One-time account setup
- Configuration
- 1. Deploy the infrastructure
- 2. Generate the TLS certificates
- 3. Build and deploy the applications
- 4. Deploy the dashboard
- 4a. API: allowlist your IPs in api/terraform.tfvars (same values as 4d),
- build the psycopg2 Lambda layer, then apply
- ALLOWED_IP_CIDRS   = ["<your IPv4>/32"]
- ALLOWED_IPV6_CIDRS = ["<your IPv6 /64 prefix>"]  (omit if no IPv6)
- 4b. Generate the UI configuration from the deployed APIs
- 4c. Build the UI
- 4d. Hosting: allowlist your IPs in infra/terraform.tfvars, then apply
- ALLOWED_IP_CIDRS   = ["<your IPv4>/32"]
- ALLOWED_IPV6_CIDRS = ["<your IPv6 /64 prefix>"]  (omit if no IPv6)
- 5. Start the demo
- Operations: resetting database state
- preview only
- perform the switchover (writer follows the routing controls, zero data loss)
- Cleanup
- Troubleshooting

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: **Introduction**

> The solution consist of

### Technology and requirements: Prerequisites

> Software on the machine

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 922,433 |
| Java | 494,715 |
| HCL | 391,675 |
| Python | 283,963 |
| Shell | 66,920 |
| Makefile | 17,047 |
| Dockerfile | 11,355 |
| CSS | 4,385 |
| HTML | 2,043 |
| Smarty | 1,868 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- apps/Makefile (capture: captured)
- infrastructure/Makefile (capture: captured)
- apps/reconciliation_app/setup.py (capture: captured)
- apps/settlement_core_matching/build.gradle (capture: captured)
- apps/settlement_egress/build.gradle (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 34
- Forks at capture: 9
- Last updated: 2026-11-11T16:46:49Z
- Last pushed: 2026-11-11T15:46:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/multi-region-resiliency-reference-implementation)
- [README](https://github.com/aws-samples/multi-region-resiliency-reference-implementation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/multi-region-resiliency-reference-implementation/issues)
- [Releases](https://github.com/aws-samples/multi-region-resiliency-reference-implementation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
