# dotnet/actions-create-pull-request

- Company: Microsoft
- Account: dotnet
- Repository: https://github.com/dotnet/actions-create-pull-request
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:44:44+00:00

## Project purpose

A GitHub action to create a pull request for changes to your repository in the actions workspace.

## Why this project is used

A GitHub action to create a pull request for changes to your repository in the actions workspace

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: TypeScript, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @actions/core, @actions/exec, @octokit/core, @octokit/plugin-paginate-rest, @octokit/plugin-rest-endpoint-methods, @types/jest, @types/node, @typescript-eslint/parser, @vercel/ncc, eslint, eslint-import-resolver-typescript, eslint-plugin-github, eslint-plugin-import, eslint-plugin-jest, jest, jest-circus, jest-environment-jsdom, js-yaml, prettier, proxy-agent, ts-jest, typescript, uuid
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/create-or-update-branch.ts, src/create-pull-request.ts, src/git-auth-helper.ts, src/git-command-manager.ts

## Setup and usage

- Usage: - uses: actions/checkout@v3
- Usage: # Make changes to pull request here
- Usage: - name: Create Pull Request
- Usage: uses: peter-evans/create-pull-request@v4
- Usage: You can also pin to a specific release version in the format @v4.x.x

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/dotnet/actions-create-pull-request/blob/main/README.md
- README SHA: 325c0180851aed44bfebff687cabe7ed342bcace
- Manifests: package.json
- Sampled source files: src/create-or-update-branch.ts, src/create-pull-request.ts, src/git-auth-helper.ts, src/git-command-manager.ts
- Git tree state: captured
- Evidence fingerprint: d92425aa97d7ce7023846c6b21a9e773f8cecb96a1fde7be9ba223010e4621af

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
