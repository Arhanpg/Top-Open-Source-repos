# aws-samples/sample-guidewire-cda-iceberg

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-guidewire-cda-iceberg](https://github.com/aws-samples/sample-guidewire-cda-iceberg)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-guidewire-cda-iceberg/blob/main/README.md)
- README blob SHA: cd6b828f091d93902d6382bd59f9cdae2a2f0d12
- README bytes captured: 24598
- README truncated at capture limit: False
- Repository ID: 1270320308
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Guidewire CDA Iceberg client

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:20:51+00:00

### Short excerpt (up to 300 words)

> Guidewire AWS account │ AWS account with permission See CONTRIBUTING for how

### README headings

- Sample: Guidewire CDA → Iceberg (S3 Tables)
- Scope
- Why this matters
- Solution capabilities
- Architecture
- Quick start
- 1. Build the jar (~19 MB)
- 2. Deploy base infrastructure (no CDA source bucket yet)
- 3. Send Guidewire the EmrJobRoleArn (CFN output) for source bucket allow-list
- 4. Upload the jar
- 5. Smoke test against one table
- 6. Re-deploy with source bucket and arm the schedule
- Run a full load with the script
- What you must update before running
- Then run the phases
- Existing deployment → clean reload:
- Fresh AWS account (nothing deployed yet):
- Optional analytics (Glue federation, Athena, dashboards) — AFTER a load:
- Prerequisites
- Project structure
- Documentation
- Querying the data
- Reconciliation
- Pricing
- Configuration
- Customization
- Exclude tables
- Exclude columns
- Drop ssn + taxid from EVERY table, and description from cc_claim only.
- No spaces — spark-submit splits the value on whitespace.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Guidewire AWS account │

### Technology and requirements: Prerequisites

> AWS account with permission

### Limitations and security: Security

> See CONTRIBUTING for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Scala | 126,225 |
| TypeScript | 116,207 |
| Shell | 50,896 |
| JavaScript | 38,903 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- build.gradle (capture: captured)
- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-04T17:20:50Z
- Last pushed: 2026-08-04T17:24:06Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-guidewire-cda-iceberg)
- [README](https://github.com/aws-samples/sample-guidewire-cda-iceberg/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-guidewire-cda-iceberg/issues)
- [Releases](https://github.com/aws-samples/sample-guidewire-cda-iceberg/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
