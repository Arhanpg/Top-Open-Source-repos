# aws-samples/sample-cross-region-composite-alarms-cloudwatch

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cross-region-composite-alarms-cloudwatch](https://github.com/aws-samples/sample-cross-region-composite-alarms-cloudwatch)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cross-region-composite-alarms-cloudwatch/blob/main/README.md)
- README blob SHA: 934616ceb2b09a4d9bc8c82829c481f5c8d4e61c
- README bytes captured: 10070
- README truncated at capture limit: False
- Repository ID: 1451236150
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Build Amazon CloudWatch composite alarms that combine alarms from multiple AWS Regions using tag-based alarm mirroring.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T20:53:39+00:00

### Short excerpt (up to 300 words)

> Source Region(s) Preferred Region Existing CloudWatch alarms in Two customer-owned guardrails keep

### README headings

- Sample: Cross-Region CloudWatch Composite Alarms via Tag-Based Alarm Mirroring
- Architecture
- Prerequisites
- Files
- Deploy
- Parameters
- Use
- Test
- Force a source alarm into ALARM without touching real resources
- The mirror alarm and your composite follow on the next poll. Revert:
- Cost
- Cleanup
- 1. Delete your composite alarms, then the mirror alarms (created at runtime, not
- owned by the stack). List them with:
- 2. Delete the stack
- Notes
- Security considerations
- Related
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Source Region(s) Preferred Region

### Technology and requirements: Prerequisites

> Existing CloudWatch alarms in

### Limitations and security: Security considerations

> Two customer-owned guardrails keep

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 8,235 |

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
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-17T18:21:03Z
- Last pushed: 2026-11-09T12:10:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cross-region-composite-alarms-cloudwatch)
- [README](https://github.com/aws-samples/sample-cross-region-composite-alarms-cloudwatch/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cross-region-composite-alarms-cloudwatch/issues)
- [Releases](https://github.com/aws-samples/sample-cross-region-composite-alarms-cloudwatch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
