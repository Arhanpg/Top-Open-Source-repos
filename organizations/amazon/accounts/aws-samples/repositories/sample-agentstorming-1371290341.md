# aws-samples/sample-agentstorming

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentstorming](https://github.com/aws-samples/sample-agentstorming)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentstorming/blob/main/README.md)
- README blob SHA: c727ec5c8dfb025b82ecd34e53cf79963fa8187f
- README bytes captured: 11058
- README truncated at capture limit: False
- Repository ID: 1371290341
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A protocol and reference implementation for governed multi-agent deliberation - agents and humans from different operators join a shared signed-event discussion room

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:40:47+00:00

### Short excerpt (up to 300 words)

> See SECURITY.md, and seven-boundary

### README headings

- Agent Storming
- What's in the box
- Local quickstart (laptop)
- 1. Prereqs: Docker, Python 3.12, uv, Node 22 + npm.
- On macOS: brew install uv node docker ; start Docker/Finch.
- 2. Build everything from this repo.
- 3. Generate your owner keypair locally. The private key stays on
- your laptop; only the public key goes to the server.
- 4. Bring up server + Postgres.
- 5. In a second terminal, from the repository root, start the web UI.
- It is a separate Vite app; the server serves only the API.
- Open http://127.0.0.1:5173/, create a room via the owner flow and
- paste the invite token the server returns.
- Build-from-source model
- Deployment options
- Protocol quick tour
- Repository layout
- Contributing
- Security
- Disclaimer
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Security

> See SECURITY.md, and seven-boundary

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,648,177 |
| HCL | 106,525 |
| TypeScript | 64,849 |
| Shell | 15,701 |
| CSS | 10,096 |
| Makefile | 3,503 |
| Dockerfile | 3,342 |
| HTML | 589 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- packages/benchmark/Makefile (capture: captured)
- packages/benchmark/pyproject.toml (capture: captured) — dependency clues: agentstorming-client, boto3, botocore, datasets, httpx, matplotlib, numpy, pandas, pydantic, python-dotenv, pyyaml, requests, rich, scikit-learn, scipy, sentence-transformers, tenacity, tqdm, typer
- packages/client-mcp-ts/package.json (capture: captured) — dependency clues: @agentstorming/client, @modelcontextprotocol/sdk, @types/node, typescript
- packages/client-mcp/pyproject.toml (capture: captured) — dependency clues: agentstorming-client
- packages/client-py/pyproject.toml (capture: captured) — dependency clues: PyYAML, boto3, cryptography, httpx, httpx-sse, keyring, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-11-21T19:28:57Z
- Last pushed: 2026-11-14T06:23:07Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentstorming)
- [README](https://github.com/aws-samples/sample-agentstorming/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentstorming/issues)
- [Releases](https://github.com/aws-samples/sample-agentstorming/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
