# aws-samples/sample-autograph-rule-engine

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-autograph-rule-engine](https://github.com/aws-samples/sample-autograph-rule-engine)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-autograph-rule-engine/blob/main/README.md)
- README blob SHA: a947159e8fa40232700cb13177fb8d66747a328d
- README bytes captured: 14015
- README truncated at capture limit: False
- Repository ID: 1304326677
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:59:35+00:00

### Short excerpt (up to 300 words)

> **Deploy-time (graph building):** 1. See CONTRIBUTING for more

### README headings

- AutoGraph Rule Engine
- Architecture
- How It Works
- Deploy
- AWS Account & Region
- Option 1: AWS profile
- Option 2: Environment variables
- Setup
- Build Lambda dependency layer.
- Versions are pinned in requirements-layer.txt and installed with --no-deps so the
- layer is reproducible; the rm -rf matters because pip --target only ever adds, so a
- package dropped from the list would otherwise keep shipping.
- Deploy
- What gets created
- Cost
- Rule Execution
- Invoke — APPROVED (good applicant)
- Invoke — DECLINED (risky applicant)
- Invoke — MANUAL_REVIEW (borderline applicant)
- Neptune Graph Queries
- Graph statistics
- → 15 rules, 18 edges, roots: [R01, R02, R04, R07, R11], leaves: [R13, R15]
- Impact analysis: what breaks if R01 (LTV calculation) changes?
- → rules_affected_if_changed: [R03, R06, R08, R12, R13, R14, R15] (7 rules impacted)
- Dependency tracing: what does R15 (final decision) depend on?
- → ancestors: [R01, R02, R03, R04, R05, R06, R14] (7 upstream rules)
- Descendants: what rules consume R04's output?
- → descendants: [R06, R09, R12, R13, R14, R15] (6 downstream rules)
- Path analysis: how does LTV flow to monthly_payment?
- → path: R01 → R03 → R08 → R12 → R13

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> **Deploy-time (graph building):** 1.

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 238,194 |
| Makefile | 4,421 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-nag, constructs, graphviz, gremlinpython, matplotlib, networkx, pydantic, pytest, pytest-cov, simpleeval

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-02T21:09:24Z
- Last pushed: 2026-10-22T20:42:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-autograph-rule-engine)
- [README](https://github.com/aws-samples/sample-autograph-rule-engine/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-autograph-rule-engine/issues)
- [Releases](https://github.com/aws-samples/sample-autograph-rule-engine/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
