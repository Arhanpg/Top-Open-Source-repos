# aws-samples/sample-sec434-leverage-the-power-of-mcp-servers-for-resource-inventory-and-compliance

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sec434-leverage-the-power-of-mcp-servers-for-resource-inventory-and-compliance](https://github.com/aws-samples/sample-sec434-leverage-the-power-of-mcp-servers-for-resource-inventory-and-compliance)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sec434-leverage-the-power-of-mcp-servers-for-resource-inventory-and-compliance/blob/main/README.md)
- README blob SHA: f1f2514c23dfc4dafa096148f41ee8769e75de91
- README bytes captured: 17974
- README truncated at capture limit: False
- Repository ID: 1439239019
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:02:00+00:00

### Short excerpt (up to 300 words)

> **Prerequisites** (nothing here needs 1. **Standard surface, thin **Not for production as-is.**

### README headings

- Leverage the power of MCP servers for resource inventory and compliance
- Quick start
- 1. deploy the demo environment (OPERATOR credentials, not the agent role).
- Creates Config recorders + rules in two Regions, an aggregator, and the least-privilege
- agent role. Idempotent. The account id is read from your credentials; nothing is hardcoded.
- 2. add the agent profile deploy.sh printed (it assumes role/sec434-posture-agent from your
- operator profile) to ~/.aws/config, then seed the drift in each Region:
- 3. run as the agent role (least privilege; see infra/org-aggregator.yaml)
- proactive (pre-deployment): evaluate a PROPOSED configuration before it exists
- (the proposed config must be IN the prompt, otherwise the agent asks you for it)
- The posture tools (`posture_mcp/server.py`)
- Design decisions (the talk)
- Layout
- `step-N-start`: start-here tags for the live-build
- Fallback: replay
- Security notes
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> **Prerequisites** (nothing here needs

### Architecture and design: Design decisions (the talk)

> 1. **Standard surface, thin

### Limitations and security: Security notes

> **Not for production as-is.**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 213,205 |
| Shell | 24,608 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, deepdiff, mcp, pytest, pytest-asyncio, pyyaml, rich, ruff, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-12-03T22:39:21Z
- Last pushed: 2026-11-19T00:22:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sec434-leverage-the-power-of-mcp-servers-for-resource-inventory-and-compliance)
- [README](https://github.com/aws-samples/sample-sec434-leverage-the-power-of-mcp-servers-for-resource-inventory-and-compliance/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sec434-leverage-the-power-of-mcp-servers-for-resource-inventory-and-compliance/issues)
- [Releases](https://github.com/aws-samples/sample-sec434-leverage-the-power-of-mcp-servers-for-resource-inventory-and-compliance/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
