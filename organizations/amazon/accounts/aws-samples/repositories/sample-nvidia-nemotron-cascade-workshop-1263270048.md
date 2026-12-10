# aws-samples/sample-nvidia-nemotron-cascade-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nvidia-nemotron-cascade-workshop](https://github.com/aws-samples/sample-nvidia-nemotron-cascade-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nvidia-nemotron-cascade-workshop/blob/main/README.md)
- README blob SHA: 2c723b223f1e4bc9df9bf7423826f66f0bb95ea9
- README bytes captured: 25415
- README truncated at capture limit: False
- Repository ID: 1263270048
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample code for two-tier LLM inference (cascading) on Amazon Bedrock, using a single Bedrock Converse API surface. NVIDIA Nemotron Nano handles routine support-ticket classification on every request; Anthropic Claude Sonnet handles cases the routing logic flags as harder. Includes a bake-off harness, sample data, and tests. Next.js + TypeScript.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:30:37+00:00

### Short excerpt (up to 300 words)

> This project started with See SECURITY.md for reporting

### README headings

- TicketTriage: model cascade examples
- Recompute the published comparison: no credentials or model calls.
- What's In The Repo
- Architecture
- Adding Jev to the existing cascade
- Existing two-tier web app
- Instructor-Led Run Of Show (Original Two-Tier Exercise)
- Quickstart
- Three-tier example and public result audit
- Existing two-tier web app
- Workshop Task: Bulk NDJSON (Original Two-Tier Exercise)
- Bake-Off: Live First, Then Dry-Run
- Review the locked test in the local UI
- open http://localhost:3000/review
- Three-Tier Evaluation (2026-09-21)
- Original Production-Shaped Locked-Test Result (2026-08-31)
- Earlier Methodology Lesson
- Models And Configuration
- Switching to newer Bedrock models
- Production Starting Point
- Project Commands
- Security, Contributing, And License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: TicketTriage: model cascade examples

> This project started with

### Limitations and security: Security, Contributing, And License

> See SECURITY.md for reporting

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 333,225 |
| JavaScript | 9,285 |
| CSS | 2,157 |
| Shell | 1,281 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-runtime, @aws-sdk/credential-providers, @modelcontextprotocol/sdk, @types/node, @types/react, @types/react-dom, autoprefixer, msw, next, postcss, react, react-dom, tailwindcss, tsx, typescript, vitest, zod
- mcp/package.json (capture: captured) — dependency clues: @modelcontextprotocol/sdk

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-09-24T19:23:28Z
- Last pushed: 2026-10-21T18:48:27Z
- Topics: amazon-bedrock, anthropic-claude, aws-samples, bedrock-converse-api, llm-cascade, llm-cost-optimization, mit-0, model-routing, nextjs, nvidia-nemotron, two-tier-inference, typescript, workshop

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nvidia-nemotron-cascade-workshop)
- [README](https://github.com/aws-samples/sample-nvidia-nemotron-cascade-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nvidia-nemotron-cascade-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-nvidia-nemotron-cascade-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
