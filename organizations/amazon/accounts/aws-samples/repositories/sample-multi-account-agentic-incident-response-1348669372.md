# aws-samples/sample-multi-account-agentic-incident-response

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-account-agentic-incident-response](https://github.com/aws-samples/sample-multi-account-agentic-incident-response)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-account-agentic-incident-response/blob/main/README.md)
- README blob SHA: 64fed14bc2954c918411ec89d2eb1220ec977368
- README bytes captured: 23183
- README truncated at capture limit: False
- Repository ID: 1348669372
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:54:28+00:00

### Short excerpt (up to 300 words)

> scripts/bootstrap.sh # CDK bootstrap, If you discover a

### README headings

- Multi-Account Agentic Incident Response on AWS — agents as first responders
- Table of contents
- The escalation path
- What the demo demonstrates
- Custom Agent Skills, measured
- Business and golden-signal metrics catch what infrastructure metrics miss
- The full axis list
- The story
- `payments-crash` — adoptions fail at checkout
- `ddb-throttle` — adoptions search degrades
- `search-crash` — search stops returning pets
- Repository map
- Get started
- Console step — do it NOW, before deploying: request Bedrock model access in
- OPS (Claude Sonnet 4.5 + Titan Text Embeddings V2) and BE (Claude). Without it
- KB ingestion and the fallback agents fail late in the deploy:
- docs/deployment.md#accounts-and-prerequisites
- Then the steps deploy-all.sh leaves to you — without these no alarm reaches an agent:
- Adapting this to your own workload
- Cost
- Cleanup
- Documentation
- Tech stack and lineage
- Security
- License
- Notices

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: docs/deployment.md#accounts-and-prerequisites

> scripts/bootstrap.sh # CDK bootstrap,

### Limitations and security: Security

> If you discover a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 575,570 |
| Python | 514,633 |
| TypeScript | 299,926 |
| JavaScript | 13,571 |
| Dockerfile | 4,364 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent-spaces/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- agents/backend-agent/Dockerfile (capture: captured)
- agents/backend-agent/pyproject.toml (capture: captured) — dependency clues: a2a-sdk, boto3, mcp, pytest, pytest-asyncio, pytest-mock, starlette, strands-agents, strands-agents-tools, uvicorn
- agents/infra/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- agents/kb-agent/Dockerfile (capture: captured)
- agents/kb-agent/pyproject.toml (capture: captured) — dependency clues: boto3, httpx, mcp, pytest, pytest-mock, strands-agents, strands-agents-tools, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-09-30T13:25:29Z
- Last pushed: 2026-11-30T13:32:00Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-account-agentic-incident-response)
- [README](https://github.com/aws-samples/sample-multi-account-agentic-incident-response/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-account-agentic-incident-response/issues)
- [Releases](https://github.com/aws-samples/sample-multi-account-agentic-incident-response/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
