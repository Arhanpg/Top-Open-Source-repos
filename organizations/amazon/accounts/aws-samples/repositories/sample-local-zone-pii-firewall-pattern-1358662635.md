# aws-samples/sample-local-zone-pii-firewall-pattern

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-local-zone-pii-firewall-pattern](https://github.com/aws-samples/sample-local-zone-pii-firewall-pattern)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-local-zone-pii-firewall-pattern/blob/main/README.md)
- README blob SHA: f71bbb2ec2565b40b65791427c759e014573102a
- README bytes captured: 40046
- README truncated at capture limit: False
- Repository ID: 1358662635
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:57:15+00:00

### Short excerpt (up to 300 words)

> All compute runs in

### README headings

- PII Firewall — Istanbul Bridge Pattern
- Quick Start
- Deploy to the Istanbul Local Zone (creates or updates the stack, launches the
- vision host, installs every host and runs the in-zone checks). The ALB accepts
- HTTPS only from this machine's public IPv4 address; add --allowed-cidr <range>
- to let a wider network in.
- Run unit tests
- Run E2E tests against a deployed stack (see below)
- Remove everything and check that nothing is left
- Architecture
- PII Detection Pipeline (Three Tiers)
- Three-Layer Defense
- Bedrock Inference
- Infrastructure
- Project Structure
- Entry Point
- Networking
- End-to-End Tests
- Identity provider (Amazon Cognito or Keycloak)
- Internal Authentication (machine-to-machine)
- Inference-Tier Authentication
- Database-Tier Authentication
- HashiCorp Vault (token map and keys)
- Encryption at rest
- Lifecycle and more than one stack
- Verified delivery and deadlines
- Proving a clean teardown
- Clean Up
- Empty the S3 documents bucket
- Delete the stack

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> All compute runs in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 3,599,902 |
| HTML | 384,420 |
| Shell | 226,862 |
| JavaScript | 53,348 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: boto3, cryptography, fastapi, numpy, opencv-python-headless, pillow, psycopg, psycopg-pool, pydantic, pyjwt, pymupdf, python-multipart, regex, requests, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-04T09:48:16Z
- Last pushed: 2026-12-03T22:42:52Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-local-zone-pii-firewall-pattern)
- [README](https://github.com/aws-samples/sample-local-zone-pii-firewall-pattern/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-local-zone-pii-firewall-pattern/issues)
- [Releases](https://github.com/aws-samples/sample-local-zone-pii-firewall-pattern/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
