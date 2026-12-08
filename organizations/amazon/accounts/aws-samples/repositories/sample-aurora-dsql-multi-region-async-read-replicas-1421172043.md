# aws-samples/sample-aurora-dsql-multi-region-async-read-replicas

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aurora-dsql-multi-region-async-read-replicas](https://github.com/aws-samples/sample-aurora-dsql-multi-region-async-read-replicas)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aurora-dsql-multi-region-async-read-replicas/blob/main/README.md)
- README blob SHA: 7eeb83ab74d7faeff81c4f26180653a5b2d55b8a
- README bytes captured: 9537
- README truncated at capture limit: False
- Repository ID: 1421172043
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:54:00+00:00

### Short excerpt (up to 300 words)

> A Python + CDK + Fargate reference implementation that reads Aurora DSQL CDC from Kinesis in one region and applies it to a target DSQL

### README headings

- Aurora DSQL Multi-Region Async Replicator
- Row-level eventual consistency (what this means in practice)
- Reading order
- Repository layout
- Build + test (local)
- Deploy
- Known limits
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Aurora DSQL Multi-Region Async Replicator

> A Python + CDK + Fargate reference implementation that reads Aurora DSQL CDC from Kinesis in one region and applies it to a target DSQL

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 264,575 |
| Dockerfile | 1,628 |
| Just | 430 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- replicator/Dockerfile (capture: captured)
- replicator/pyproject.toml (capture: captured) — dependency clues: aioboto3, boto3, click, crc32c, moto, mypy, psycopg, pydantic, pytest, pytest-asyncio, pytest-cov, rich, ruff, structlog, types-boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-09T20:28:36Z
- Last pushed: 2026-11-12T20:53:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aurora-dsql-multi-region-async-read-replicas)
- [README](https://github.com/aws-samples/sample-aurora-dsql-multi-region-async-read-replicas/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aurora-dsql-multi-region-async-read-replicas/issues)
- [Releases](https://github.com/aws-samples/sample-aurora-dsql-multi-region-async-read-replicas/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
