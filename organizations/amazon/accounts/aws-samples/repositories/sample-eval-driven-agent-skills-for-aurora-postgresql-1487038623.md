# aws-samples/sample-eval-driven-agent-skills-for-aurora-postgresql

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eval-driven-agent-skills-for-aurora-postgresql](https://github.com/aws-samples/sample-eval-driven-agent-skills-for-aurora-postgresql)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eval-driven-agent-skills-for-aurora-postgresql/blob/main/README.md)
- README blob SHA: 495e3c1bf9d6452b31e0ec905a25554b5c66be03
- README bytes captured: 16948
- README truncated at capture limit: False
- Repository ID: 1487038623
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

DAT432: turn database runbooks into measurable agent skills for Amazon Aurora PostgreSQL. Work three incidents, compare an Amazon Bedrock AgentCore agent with and without each skill on live Aurora, and write Python recovery checks that prove the customer recovered.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T22:00:16+00:00

### Short excerpt (up to 300 words)

> flowchart TB U(["Participant"]):::person --> To report a security

### README headings

- Build eval-driven skills for Aurora PostgreSQL operations (DAT432)
- Why this workshop
- At a glance
- The three labs
- How a lab works
- Architecture
- Results
- Run it yourself
- Repository layout
- Validation
- Every Python test, several processes at a time
- CI checks both the default artifact and the hosted Node server artifact.
- Learn more
- Security and license

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> flowchart TB U(["Participant"]):::person -->

### Limitations and security: Security and license

> To report a security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 9,084,765 |
| TypeScript | 4,213,273 |
| JavaScript | 1,803,200 |
| Shell | 171,452 |
| Java | 55,712 |
| CSS | 39,950 |
| Dockerfile | 8,364 |
| HTML | 5,974 |
| Cedar | 5,573 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agenteats-app/package.json (capture: captured) — dependency clues: @axe-core/playwright, @eslint/js, @hookform/resolvers, @radix-ui/react-accordion, @radix-ui/react-alert-dialog, @radix-ui/react-avatar, @radix-ui/react-checkbox, @radix-ui/react-collapsible, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-label, @radix-ui/react-popover, @radix-ui/react-progress, @radix-ui/react-radio-group, @radix-ui/react-scroll-area, @radix-ui/react-select, @radix-ui/react-separator, @radix-ui/react-slider, @radix-ui/react-slot, @radix-ui/react-switch
- agenteats/pyproject.toml (capture: captured) — dependency clues: boto3, mypy, pytest, ruff
- backend/pyproject.toml (capture: captured) — dependency clues: PyJWT, boto3, fastapi, httpx, mypy, pytest, ruff, sse-starlette, strands-agents, uvicorn
- evals/pyproject.toml (capture: captured) — dependency clues: boto3, mypy, pytest, pyyaml, ruff
- mcp-server/pyproject.toml (capture: captured) — dependency clues: boto3, mcp, mypy, pgparse, psycopg, pytest, ruff, sqlparse
- scenarios/pyproject.toml (capture: captured) — dependency clues: boto3, cedarpy, mypy, psycopg, pytest, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-07T14:27:16Z
- Last pushed: 2026-12-25T14:49:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eval-driven-agent-skills-for-aurora-postgresql)
- [README](https://github.com/aws-samples/sample-eval-driven-agent-skills-for-aurora-postgresql/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eval-driven-agent-skills-for-aurora-postgresql/issues)
- [Releases](https://github.com/aws-samples/sample-eval-driven-agent-skills-for-aurora-postgresql/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
