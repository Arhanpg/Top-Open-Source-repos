# aws-samples/sample-agentic-aurora-fleet-patching

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-aurora-fleet-patching](https://github.com/aws-samples/sample-agentic-aurora-fleet-patching)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-aurora-fleet-patching/blob/main/README.md)
- README blob SHA: df985efa86ce9a785e62bc77870d2352bad9f83d
- README bytes captured: 8455
- README truncated at capture limit: False
- Repository ID: 1430344190
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Agentic AI for Amazon Aurora fleet patching and upgrades with human-in-the-loop approval, built on Amazon Bedrock and AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:55:10+00:00

### Short excerpt (up to 300 words)

> Deploys the UI and To report a security

### README headings

- Agentic Aurora Fleet Patching
- Quick Start (Scan-Only Mode)
- 1. Pick a Region and look up your network. This finds your default VPC.
- Using your own VPC instead? Set VPC_ID, SG_ID, SUBNET_IDS (two public subnets,
- first in AZ "a", second in AZ "b") and PRIVATE_CIDRS (two unused ranges inside
- the VPC's address range) yourself.
- 2. Make a secret token. The API refuses scans and upgrades without it.
- Save it somewhere safe: you need the same token if you deploy again.
- 3. Get the code and build it
- 4. Set up CDK (bootstrap is needed once per account and Region)
- 5. Deploy
- Before You Run Upgrades
- Cleanup
- Documentation
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start (Scan-Only Mode)

> Deploys the UI and

### Limitations and security: Security

> To report a security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 597,268 |
| JavaScript | 136,906 |
| Shell | 14,395 |
| HTML | 305 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, boto3-stubs, constructs, fastapi, httpx, mangum, moto, mypy, psycopg2-binary, pydantic, pytest, pytest-cov, ruff
- requirements.txt (capture: captured) — dependency clues: boto3
- api/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, mangum, psycopg2-binary, pydantic, uvicorn
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- traffic-gen/requirements.txt (capture: captured) — dependency clues: boto3, psycopg2-binary
- ui/package.json (capture: captured) — dependency clues: @vitejs/plugin-react, react, react-dom, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-11-10T21:11:22Z
- Last pushed: 2026-11-10T17:25:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-aurora-fleet-patching)
- [README](https://github.com/aws-samples/sample-agentic-aurora-fleet-patching/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-aurora-fleet-patching/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-aurora-fleet-patching/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
