# kyma-project/md-check-link

- Company: SAP
- Account: kyma-project
- Repository: https://github.com/kyma-project/md-check-link
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:47:47+00:00

## Project purpose

This tool was created as a a fork of markdown-link-check with added support for checking links to docsify aliases. During the development it turned out that the original tool is not maintained anymore, and too many changes are required to make it performant and fully functional. Therefore, it was decided to create a new tool with a new name and keep only similar configuration options and reporting format.

## Why this project is used

Tool for checking links in markdown files. Supports also links to the website hosted with docsify.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: async, chalk, commander, eslint, isemail, markdown-link-extractor
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: md-check-link.js

## Setup and usage

- Installation: npm install -g md-check-link
- Usage: Usage: md-check-link [options] [filesOrFolders...]
- Usage: -V, --version output the version number
- Usage: -n, --parallel number of parallel requests (default: 2)
- Usage: -c, --config [config] apply a config file (JSON), holding e.g. url specific header configuration
- Usage: -q, --quiet displays errors only
- Usage: -h, --help display help for command
- Usage: md-check-link -n 8 -c config.json docs

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/kyma-project/md-check-link/blob/main/README.md
- README SHA: 88a8127605bf5acd7dc5535684a952ddc8d94133
- Manifests: package.json
- Sampled source files: md-check-link.js
- Git tree state: captured
- Evidence fingerprint: d0dab401acb02cc8e7209d9b1a537b9ee02853b78d82c4fc1d6bae434a9d3eda

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
