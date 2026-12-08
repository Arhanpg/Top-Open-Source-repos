# aws-samples/sample-ai-qa-test-engine

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-qa-test-engine](https://github.com/aws-samples/sample-ai-qa-test-engine)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-qa-test-engine/blob/main/README.md)
- README blob SHA: fbb523dafd2581efbbb4cfcc1f8e3bbeb9c371f9
- README bytes captured: 36951
- README truncated at capture limit: False
- Repository ID: 1253619403
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:06:52+00:00

### Short excerpt (up to 300 words)

> uv sync User → Orchestrator Agent

### README headings

- AI QA Test Engine
- Architecture
- Quick Start
- Install (from workspace root)
- Run sample tests
- Translate only (no execution)
- Windows
- Windows native setup
- Features
- AgentCore Deployment (Parallel Execution at Scale)
- Architecture
- S3 Structure
- Two-Team Deployment Model
- Step 1: Admin — Pre-create IAM Role (Optional)
- Step 2: Admin — Deploy Infrastructure (One-Time)
- With pre-created role
- Or let CFN create the role
- Step 3: Admin — Grant Developer Permissions
- Step 4: Developer — Update Agent Code (Ongoing)
- Update both agents (~2-3 min)
- Update only the test runner
- Update only the orchestrator
- Fire and forget (don't wait for build)
- Set custom idle timeout (default: 900s / 15 min)
- Step 5: Invoke
- Upload tests to S3
- Invoke orchestrator (payload must be base64-encoded for AWS CLI)
- Run only @smoke scenarios
- Exclude @negative-test scenarios
- Combine tags (AND/OR)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install (from workspace root)

> uv sync

### Architecture and design: Architecture

> User → Orchestrator Agent

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 249,141 |
| Shell | 50,053 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: ai-qa-test-engine, ai-qa-test-engine-cli
- packages/agentcore-orchestrator/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3
- packages/agentcore-runner/pyproject.toml (capture: captured) — dependency clues: ai-qa-test-engine, bedrock-agentcore, boto3, gherkin-official, nova-act, openpyxl, pydantic, pydantic-settings, python-dotenv
- packages/cli/pyproject.toml (capture: captured) — dependency clues: ai-qa-test-engine, click
- packages/core/pyproject.toml (capture: captured) — dependency clues: Pillow, boto3, gherkin-official, nova-act, openpyxl, pydantic, pydantic-settings, python-dotenv, questionary, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-06-17T20:42:37Z
- Last pushed: 2026-06-16T18:45:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-qa-test-engine)
- [README](https://github.com/aws-samples/sample-ai-qa-test-engine/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-qa-test-engine/issues)
- [Releases](https://github.com/aws-samples/sample-ai-qa-test-engine/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
