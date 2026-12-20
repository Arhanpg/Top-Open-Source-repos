# aws-samples/sample-context-evals

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-context-evals](https://github.com/aws-samples/sample-context-evals)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-context-evals/blob/main/README.md)
- README blob SHA: 3d8d42b64af327ecc10f60672590b06fe285f27e
- README bytes captured: 51081
- README truncated at capture limit: False
- Repository ID: 1498135288
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T20:46:15+00:00

### Short excerpt (up to 300 words)

> See CONTRIBUTING for more

### README headings

- Context evals
- Harness
- Synthetic benchmark
- Owner review by an oracle agent (synthetic only)
- a person fills `decision` in $SET/owner_review_human.csv (saved as, say, human.csv), then:
- Second opinion (Q163)
- then the person fills `decision` in the rewritten $SET/owner_review_human.csv and imports it without --by
- Tie-break (Q170)
- then the person's rewritten $SET/owner_review_human.csv, without --by
- Settling with no person (Q171)
- Synthetic benchmark on AWS
- Deploy
- Run the arms on AWS
- Curate the Agent Context by file (curate)
- Freeze the curated Agent Context (context state)
- Disclose the curation in the report and its cost in the TCO
- Price AWS calls from the bill (pricing run)
- at least 24 h after day 2 ends (3 Cost Explorer requests, $0.03):
- Docs
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,059,728 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, claude-agent-sdk, duckdb, matplotlib, pyyaml, sqlglot
- infra/pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, duckdb

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-12-17T14:08:35Z
- Last pushed: 2026-12-15T17:42:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-context-evals)
- [README](https://github.com/aws-samples/sample-context-evals/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-context-evals/issues)
- [Releases](https://github.com/aws-samples/sample-context-evals/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
