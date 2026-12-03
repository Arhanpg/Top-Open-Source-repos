---
repository: affaan-m/ecc
url: https://github.com/affaan-m/ECC
category: ai-coding-software-engineering
subcategory: agent-skills
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, npm package.json, pyproject.toml and root LICENSE inspected
---

# affaan-m/ecc

**GitHub:** [https://github.com/affaan-m/ECC](https://github.com/affaan-m/ECC)  
**Category:** AI coding and software engineering / cross-agent harness and skills toolkit  
**Default branch:** `main`  
**Audit status:** Manual static review of the agent-harness feature set, npm distribution metadata, Python subproject metadata and license. No installer, plugin host, GitHub App or agent workflow was run.

## Technology stack

- **Distribution:** npm package `ecc-universal`, version 2.2.3 in the inspected manifest; package is published as an ES module.
- **Languages / tools:** Shell, JavaScript/TypeScript, Python, Go, Java, Perl and Markdown are represented in the repository.
- **Agent-host integration:** Dedicated configuration and plugin directories for Codex, OpenCode, Cursor, Gemini CLI, Claude Code and other supported agent harnesses.
- **Toolkit components:** Agent Skills, hooks, rules, commands, MCP configuration, schemas, install/update scripts, health checks and evaluation utilities.
- **Python subproject:** Root `pyproject.toml` separately declares an alpha package named `llm-abstraction`, requiring Python 3.11+ and depending on Anthropic/OpenAI SDKs. This is distinct from the npm package.
- **License:** MIT.

## Core features

- Provides a reusable “agent harness” toolkit rather than a standalone coding model.
- Distributes portable skills, hooks, rules, commands and MCP conventions across multiple coding-agent hosts.
- Includes guided installation, configuration merging, health checks and host compatibility validation.
- Provides workflows for planning, TDD, code review, security, debugging, orchestration, memory and release checks.
- Includes scripts for auditing the local agent platform, evaluating harness behavior and checking installed components.
- Offers a separate ECC Tools GitHub App/hosted Pro service; the README describes paid private-repository features, while the repository itself remains MIT-licensed.

## Why and how it is useful

ECC is useful when a developer wants consistent engineering practices and shared agent capabilities across several coding assistants instead of maintaining unrelated prompt/skill collections for each host. Its scripts and install packages provide a more structured harness layer than a single `AGENTS.md` or `CLAUDE.md` file.

## Evidence and verification status

- [Upstream README](https://github.com/affaan-m/ECC/blob/main/README.md)
- [npm package manifest](https://github.com/affaan-m/ECC/blob/main/package.json)
- [Python subproject metadata](https://github.com/affaan-m/ECC/blob/main/pyproject.toml)
- [LICENSE](https://github.com/affaan-m/ECC/blob/main/LICENSE)
- Verified: npm package identity/version, package contents, language/tool footprint, separate Python package metadata, documented host integrations and MIT license.
- **Distribution caveat:** The Python `llm-abstraction` project described by `pyproject.toml` is a separate package within the repository; do not conflate its runtime/API with the main `ecc-universal` npm toolkit.
- **Supply-chain caveat:** The project warns users to install only from its official GitHub repository, npm packages, Marketplace app or official website. Do not use unofficial mirrors or copy-pasted binaries.
- **Service boundary:** ECC Pro/GitHub App is a hosted product and has its own pricing/account requirements; it is not implied by the MIT-licensed repository alone.
- Not verified: installation in any agent host, hook/skill activation, MCP behavior, local security posture, GitHub App functionality or benchmarked improvements to coding quality.
