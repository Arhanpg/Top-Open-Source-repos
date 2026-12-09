# aws-samples/sample-managed-kb-connector-setup

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-managed-kb-connector-setup](https://github.com/aws-samples/sample-managed-kb-connector-setup)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-managed-kb-connector-setup/blob/main/README.md)
- README blob SHA: c41730a38a2d15ce3df9d54b98429ac7afdc4834
- README bytes captured: 42524
- README truncated at capture limit: False
- Repository ID: 1353996037
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:06:03+00:00

### Short excerpt (up to 300 words)

> Five commands cover the Requires **Python 3.11+**. pip The core of the This tool provisions identity

### README headings

- KB Connector Helper
- What it does
- What's supported
- Install
- or, for development (tests, linting):
- add the MCP server (optional):
- Quick start
- 1. Create a config. Either run the interactive builder, or copy the
- example file and edit it (often faster).
- or
- 2. Edit the 'docs-site' connector in your new kb-connector.toml and point
- seed_urls at a site you own or may crawl. The shipped value is a
- placeholder, so skipping this indexes nothing.
- 3. Set up the connector and start the first ingestion in one go.
- 4. Confirm it works (single retrieve for non-ACL connectors).
- 5. If something's wrong, find out why.
- sync_scope controls how far the crawler follows links. Valid values:
- PATH_SPECIFIC, SUB_DOMAINS, ALL_DOMAINS, DOMAINS_ONLY
- sync_scope = "SUB_DOMAINS"
- Configuration
- Least-privilege alternative to the default tenant-wide grant: the app can
- only reach sites you explicitly grant it. Off by default because each site
- needs its own grant, including any you add later.
- Optional. validate uses these to drive the ACL retrieve trio.
- Prefix every derived resource name (role, secret, KB, data source) so two
- teams can both have a connector called "engineering-sp" without colliding on
- `kb-connector-engineering-sp-role`.
- Encrypt the connector secret and certificate object with your own KMS key
- instead of the AWS-managed one. Adds a key-policy gate on top of IAM; the KB
- role is granted kms:Decrypt on it automatically. Costs a monthly key charge.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> Five commands cover the

### Getting started and usage: Install

> Requires **Python 3.11+**. pip

### Architecture and design: How it works

> The core of the

### Limitations and security: Security and identity model

> This tool provisions identity

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,008,160 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: asn1crypto, boto3, boto3-stubs, cryptography, mcp, mypy, pyflakes, pytest, pytest-cov, requests, tomli-w
- src/kb_connector/cli/setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 0
- Last updated: 2026-11-28T17:52:36Z
- Last pushed: 2026-11-13T17:36:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-managed-kb-connector-setup)
- [README](https://github.com/aws-samples/sample-managed-kb-connector-setup/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-managed-kb-connector-setup/issues)
- [Releases](https://github.com/aws-samples/sample-managed-kb-connector-setup/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
