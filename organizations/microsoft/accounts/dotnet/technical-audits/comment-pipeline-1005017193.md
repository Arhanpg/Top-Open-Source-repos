# dotnet/comment-pipeline

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/comment-pipeline
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:14:14+00:00

## Project purpose

Run workflows with comment commands

## Why this project is used

Run workflows with comment commands

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/github, @types/node, @typescript-eslint/parser, @vercel/ncc, eslint, eslint-plugin-github, eslint-plugin-jest, jest, js-yaml, prettier, ts-jest, typescript, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/inputs.ts, src/main.ts, src/outputs.ts, src/parse-outpits.ts

## Setup and usage

- Getting Started: Check out the Example Workflow.
- Getting Started: runs-on: ubuntu-latest
- Getting Started: if: ${{ github.event.issue.pull_request }}
- Getting Started: command: ${{ steps.parse-comment.outputs.command }}
- Getting Started: - uses: drewwyatt/comment-pipeline@v1
- Getting Started: comment: ${{ toJSON(github.event.comment) }}
- Getting Started: github-token: ${{ secrets.GITHUB_TOKEN }}
- Getting Started: runs-on: ubuntu-latest

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/comment-pipeline/blob/main/README.md
- README SHA: 688b0abb9e8cca29df629e9012c60016e02467b5
- Manifests: package.json
- Sampled source files: src/inputs.ts, src/main.ts, src/outputs.ts, src/parse-outpits.ts
- Git tree state: captured
- Evidence fingerprint: 8dfddcdf5916b9217d8f4014b9cab49b5d78cea4666fcb32e82ac6bf2175a016

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
