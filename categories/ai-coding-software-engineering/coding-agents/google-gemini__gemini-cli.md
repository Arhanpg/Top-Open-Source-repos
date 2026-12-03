---
repository: google-gemini/gemini-cli
url: https://github.com/google-gemini/gemini-cli
category: ai-coding-software-engineering
subcategory: coding-agents
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json and Apache-2.0 LICENSE inspected
---

# google-gemini/gemini-cli

**GitHub:** [https://github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)  
**Category:** AI coding and software engineering / terminal coding agents  
**Default branch:** `main`  
**Audit status:** Manual static review of the CLI's current positioning, npm workspace metadata, access notice and license. No install, Google Cloud identity setup or coding-agent session was run.

## Technology stack

- **Runtime:** Node.js 20+ in the inspected root `package.json`.
- **Distribution:** npm package `@google/gemini-cli`; version 0.73.0 nightly snapshot in the inspected manifest.
- **Codebase:** TypeScript/JavaScript monorepo with workspaces under `packages/*`.
- **Application features:** Terminal coding agent, tool integrations, settings/configuration system, IDE companion, Docker/Podman sandbox and evaluation/test harnesses.
- **Build/test:** npm workspace scripts, esbuild, Vitest, integration tests, performance/memory test suites and sandbox build scripts.
- **License:** Apache-2.0.

## Core features

- Terminal agent for querying and editing large codebases.
- Can run tools and commands, use model-backed workflows and connect to developer environments.
- Includes an IDE companion, sandboxed integration-test options and evaluation tooling.
- Supports stable, preview and nightly npm release channels, documented in the README.
- The current README directs users to Antigravity CLI for newer Gemini models and personal/free Google AI access.

## Why and how it is useful

Gemini CLI remains relevant as a terminal coding agent for organizations using the supported Google Cloud Code Assist products or legacy paid API/Vertex credentials. However, its current access and model positioning differ substantially from older guides that presented it as a free personal Gemini CLI.

## Evidence and verification status

- [Upstream README](https://github.com/google-gemini/gemini-cli/blob/main/README.md)
- [Root package.json](https://github.com/google-gemini/gemini-cli/blob/main/package.json)
- [LICENSE](https://github.com/google-gemini/gemini-cli/blob/main/LICENSE)
- [Google's CLI transition notice](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
- Verified: Node requirement, npm package/version snapshot, monorepo/scripts, Apache-2.0 license and current access/model notice in README.
- **Critical availability caveat (README dated status checked 3 December 2026):** The README says the project is designed for Gemini Code Assist Standard/Enterprise and Code Assist for GitHub on Google Cloud; free individual and Google AI Pro/Ultra access moved to Antigravity CLI on 18 June 2026.
- **Model caveat:** The README says Gemini CLI is not tuned for Gemini 4+ and should not be used to benchmark those models. It directs users to Antigravity CLI for Gemini 4+ workflows.
- **Compatibility caveat:** The inspected package version is a nightly snapshot. Use the stable release and official setup guide for a supported production environment.
- Not verified: entitlement activation, API access, sandbox isolation, model behavior, coding quality, benchmark validity or deployment reliability.
