# aws-samples/sample-cur-backfill-missing-cost-allocation-tags

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cur-backfill-missing-cost-allocation-tags](https://github.com/aws-samples/sample-cur-backfill-missing-cost-allocation-tags)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cur-backfill-missing-cost-allocation-tags/blob/main/README.md)
- README blob SHA: daa495976f22e67f74e08a8d56d6be64ac17d107
- README bytes captured: 45133
- README truncated at capture limit: False
- Repository ID: 1459960696
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Rebuilds cost allocation tags missing in past months of CUR 2.0 from each resource's tag history, and publishes an Amazon Athena view that the Cloud Intelligence Dashboards can read instead of the CUR table.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:48:00+00:00

### Short excerpt (up to 300 words)

> config/backfill.json ─┐ overrides/*.csv ──────┼─► CUR 2.0 (Data Exports) See SECURITY.md for how

### README headings

- Backfill missing cost allocation tags in CUR 2.0 with Amazon Athena
- Contents
- How it works
- Cost
- Prerequisites
- Regions
- Structure
- Local tests and scans
- Deploy
- Deploy without the script
- Naming and tagging
- Encryption with a customer managed key
- First run
- Validating a run
- Connecting CID (once)
- Configuration (`config/backfill.json`)
- Inputs
- CUR 2.0 table (read only)
- Overrides (`overrides/*.csv`)
- Outputs
- Scenarios
- Operations
- Troubleshooting
- Monitoring
- Cleanup
- Security
- Design notes
- Why one table per run and two views
- Objects and data
- Alternatives considered

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> config/backfill.json ─┐ overrides/*.csv ──────┼─►

### Technology and requirements: Prerequisites

> CUR 2.0 (Data Exports)

### Limitations and security: Security

> See SECURITY.md for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 80,674 |
| Shell | 4,053 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-16T12:38:40Z
- Last pushed: 2026-11-16T12:38:58Z
- Topics: amazon-athena, aws, aws-step-functions, cloud-intelligence-dashboards, cloudformation, cost-allocation-tags, cost-and-usage-report, finops

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cur-backfill-missing-cost-allocation-tags)
- [README](https://github.com/aws-samples/sample-cur-backfill-missing-cost-allocation-tags/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cur-backfill-missing-cost-allocation-tags/issues)
- [Releases](https://github.com/aws-samples/sample-cur-backfill-missing-cost-allocation-tags/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
