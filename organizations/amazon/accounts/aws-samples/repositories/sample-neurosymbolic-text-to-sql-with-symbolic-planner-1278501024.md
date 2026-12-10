# aws-samples/sample-neurosymbolic-text-to-SQL-with-symbolic-planner

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-neurosymbolic-text-to-SQL-with-symbolic-planner](https://github.com/aws-samples/sample-neurosymbolic-text-to-SQL-with-symbolic-planner)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-neurosymbolic-text-to-SQL-with-symbolic-planner/blob/main/README.md)
- README blob SHA: bd8a37e062568907b2d958d9842ed01a16066745
- README bytes captured: 37249
- README truncated at capture limit: False
- Repository ID: 1278501024
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:19:25+00:00

### Short excerpt (up to 300 words)

> For each (schema, natural-language examples/example0.py … example3.py are Python 3.11+ (uses tomllib, The planner is bounded

### README headings

- Text-to-SQL Planner
- Goals
- Quick start
- 1. cvc5 (SMT solver — needed at runtime)
- 2. Python deps (uv recommended; pip works too)
- 3. AWS credentials with Bedrock access for the Claude model
- (Anthropic API key is NOT used; we go through Bedrock.)
- 4. Run an example
- Requirements
- Usage
- CLI
- Python API
- Examples folder
- Tests
- Architecture
- High-level pipeline
- What runs where
- Relational algebra operators
- Extended DRC
- What "verified" means here
- Repository layout
- BIRD benchmark
- What it does
- Downloading BIRD
- What `--split` means
- Manual install (fallback)
- BIRD wraps the contents in a dated directory whose name rotates
- between cleanup releases; rename it to plain ``dev``.
- Some releases ship the per-database SQLite files as a separate
- nested archive — extract it in place if present.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> For each (schema, natural-language

### Getting started and usage: Examples folder

> examples/example0.py … example3.py are

### Technology and requirements: Requirements

> Python 3.11+ (uses tomllib,

### Limitations and security: Limitations

> The planner is bounded

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,570,679 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, hypothesis, pydantic, pytest, pytest-asyncio

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-25T20:55:48Z
- Last pushed: 2026-10-06T04:35:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-neurosymbolic-text-to-SQL-with-symbolic-planner)
- [README](https://github.com/aws-samples/sample-neurosymbolic-text-to-SQL-with-symbolic-planner/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-neurosymbolic-text-to-SQL-with-symbolic-planner/issues)
- [Releases](https://github.com/aws-samples/sample-neurosymbolic-text-to-SQL-with-symbolic-planner/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
