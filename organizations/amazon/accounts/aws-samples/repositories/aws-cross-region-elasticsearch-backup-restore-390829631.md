# aws-samples/aws-cross-region-elasticsearch-backup-restore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-cross-region-elasticsearch-backup-restore](https://github.com/aws-samples/aws-cross-region-elasticsearch-backup-restore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-cross-region-elasticsearch-backup-restore/blob/main/README.md)
- README blob SHA: 98193b3ad35b0b7fdc6c0c842c38e055dc6f2434
- README bytes captured: 4745
- README truncated at capture limit: False
- Repository ID: 390829631
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS Cross Region OpenSearch Backup Restore

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T06:32:55+00:00

### Short excerpt (up to 300 words)

> The step function calls

### README headings

- AWS Cross Region OpenSearch Backup Restore:
- How it works:
- Pre-requisites:
- Setup:
- 1. Build the typescript project and deploy sam template
- 2. Register the snapshot s3 bucket in the source and destination ES domain
- 3. Add Lambda Execution Roles to OpenSearch Access Policy
- 4. Run Step Function manually and test
- Note:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works:

> The step function calls

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 7,269 |
| Python | 1,180 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- src/es-backup-scheduler/package.json (capture: captured) — dependency clues: @acuris/aws-es-connection, @elastic/elasticsearch, @types/aws-lambda, @types/node, aws-sdk, cpx, quicktype, ts-node, typescript
- src/es-snapshot-restore/package.json (capture: captured) — dependency clues: @acuris/aws-es-connection, @elastic/elasticsearch, @types/aws-lambda, @types/node, aws-sdk, cpx, quicktype, ts-node, typescript
- src/es-snapshot-validate-state/package.json (capture: captured) — dependency clues: @acuris/aws-es-connection, @elastic/elasticsearch, @types/aws-lambda, @types/node, aws-sdk, cpx, quicktype, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 9
- Forks at capture: 1
- Last updated: 2026-01-22T02:10:59Z
- Last pushed: 2021-12-18T21:19:26Z
- Topics: automation, aws, backup, cross-region, elasticsearch, lambda, opensearch, restore, step-functions

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-cross-region-elasticsearch-backup-restore)
- [README](https://github.com/aws-samples/aws-cross-region-elasticsearch-backup-restore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-cross-region-elasticsearch-backup-restore/issues)
- [Releases](https://github.com/aws-samples/aws-cross-region-elasticsearch-backup-restore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
