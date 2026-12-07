# aws-samples/sample-agentic-readiness-analysis-orchestrator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-readiness-analysis-orchestrator](https://github.com/aws-samples/sample-agentic-readiness-analysis-orchestrator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-readiness-analysis-orchestrator/blob/main/README.md)
- README blob SHA: 690b49b2116efe99488165d88efbf8ccb3c037b3
- README bytes captured: 18016
- README truncated at capture limit: False
- Repository ID: 1187028233
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Evaluate your service portfolio's readiness for agentic AI adoption and modernization

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:28:10+00:00

### Short excerpt (up to 300 words)

> **A managed definition assesses diff -q advisor/SKILL.md ~/.claude/skills/modernization-advisor/SKILL.md See SECURITY.md. Treat analysis

### README headings

- Agentic & Modernization Readiness for AWS Transform
- Repository Structure
- Components
- `definitions/managed/` — the 4 managed TDs
- Managed vs custom — the split is scope, not purpose
- `definitions/custom/` — the custom TDs
- `advisor/` — the modernization-advisor skill
- re-copy after pulling; a stale copy confidently calls commands the installed CLI does not have
- `harness/` — the change-impact harness
- `examples/` — EBA config
- Quickstart
- Check the CLI version. `atx --version` reports the installing tool manager's version,
- not atx's — resolve the install path instead. There is no `atx update`; re-run the installer.
- Region: only us-east-1 resolves for the definition/credential endpoint
- No server to start — analyses run in-process. This is just a health check.
- Add a local source (absolute path to a parent directory containing repos,
- each of which must contain a .git directory for discovery to find it)
- Discover repositories
- Run ARA (per-repo + portfolio aggregation), then poll
- Run MODA (after ARA — do not run both concurrently)
- Inspect findings
- One publish per definition, per account. Only `containerize-service` differs: it needs
- --category remediation, because it runs through `atx ct remediation create`.
- Then run it. The dependency graph consumes the per-repo MOD report JSON, not source,
- so it finishes in minutes rather than hours.
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Managed vs custom — the split is scope, not purpose

> **A managed definition assesses

### Getting started and usage: re-copy after pulling; a stale copy confidently calls commands the installed CLI does not have

> diff -q advisor/SKILL.md ~/.claude/skills/modernization-advisor/SKILL.md

### Limitations and security: Security

> See SECURITY.md. Treat analysis

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 964,130 |
| PHP | 163,111 |
| Shell | 83,399 |
| TypeScript | 9,638 |
| Dockerfile | 4,861 |
| Java | 4,475 |
| COBOL | 2,423 |
| C++ | 1,911 |
| ColdFusion | 1,864 |
| Visual Basic .NET | 1,748 |
| JavaScript | 1,515 |
| Visual Basic 6.0 | 1,436 |
| Ruby | 1,065 |
| JCL | 740 |
| Makefile | 305 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- harness/requirements.txt (capture: captured) — dependency clues: boto3, pytest, pyyaml
- tools/bpmn-analyzer/requirements.txt (capture: captured) — dependency clues: hypothesis, lxml, pytest
- harness/fixtures/monolith/Dockerfile (capture: captured)
- harness/fixtures/modern/modern-catalog-graphql/package.json (capture: captured) — dependency clues: @apollo/server, @as-integrations/aws-lambda, @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @types/node, eslint, graphql, typescript, vitest
- harness/fixtures/modern/modern-claims-agent/requirements.txt (capture: captured) — dependency clues: boto3, langchain-aws, opensearch-py, psycopg2-binary
- harness/fixtures/modern/modern-orders-service/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 10
- Forks at capture: 4
- Last updated: 2026-10-21T17:32:04Z
- Last pushed: 2026-10-14T18:39:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-readiness-analysis-orchestrator)
- [README](https://github.com/aws-samples/sample-agentic-readiness-analysis-orchestrator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-readiness-analysis-orchestrator/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-readiness-analysis-orchestrator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
