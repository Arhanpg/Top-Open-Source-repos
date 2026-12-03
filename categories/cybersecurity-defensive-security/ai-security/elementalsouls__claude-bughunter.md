---
repository: elementalsouls/claude-bughunter
url: https://github.com/elementalsouls/claude-bughunter
category: cybersecurity-defensive-security
subcategory: ai-security
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, LICENSE and plugin/skill layout inspected
---

# elementalsouls/claude-bughunter

**GitHub:** [https://github.com/elementalsouls/claude-bughunter](https://github.com/elementalsouls/claude-bughunter)  
**Category:** Cybersecurity and defensive security / AI-assisted security research skills  
**Default branch:** `main`  
**Audit status:** Manual static review of the Claude Code skill bundle, supporting CLI package, repository layout and MIT license. No reconnaissance, vulnerability test, external target or MCP integration was run.

## Technology stack

- **Project type:** Claude Code plugin/skill bundle with a supporting terminal CLI.
- **Skill integration:** Claude Code plugin marketplace, namespaced skills, slash commands and MCP-related integrations described in the README.
- **CLI package:** `claude-bughunter` version 2.1.0; Python 3.9+; setuptools; CLI entry point `cbh`.
- **Runtime dependencies:** The inspected Python package has no mandatory third-party dependencies; HTTP requests are optional.
- **Content:** Markdown skills, JSON data files, workflow templates, engagement scaffolding, tests and documentation.
- **License:** MIT for the project code under the root LICENSE. The repository also contains a separate `LICENSE-CONTENT`; review that file for the terms applicable to bundled research/content assets.

## Core features

- Provides reusable security-research skills, commands and engagement workflow guidance for a Claude Code environment.
- README reports 85 skills and 16 slash commands covering vulnerability-class research, assessment planning, validation, reporting and evidence handling.
- Includes a `cbh` CLI for terminal-side reconnaissance/classification/triage/report workflows as described in the package metadata.
- Provides project/engagement scaffolding and optional HackerOne/MCP-related integration paths.
- Documents evidence hygiene, PII redaction and scope-aware engagement practices.

## Why and how it is useful

Claude BugHunter is useful as an AI-agent instruction pack for authorized application-security assessments and bug-bounty engagements. It provides reusable research workflows and reporting conventions, while the connected Claude Code environment performs the actual work. It is not a standalone vulnerability scanner or a replacement for human validation.

## Evidence and verification status

- [Upstream README](https://github.com/elementalsouls/claude-bughunter/blob/main/README.md)
- [Python package metadata](https://github.com/elementalsouls/claude-bughunter/blob/main/pyproject.toml)
- [LICENSE](https://github.com/elementalsouls/claude-bughunter/blob/main/LICENSE)
- [Content license](https://github.com/elementalsouls/claude-bughunter/blob/main/LICENSE-CONTENT)
- Verified: CLI package/version, Python floor, dependency declaration, README skill/command counts, plugin structure and MIT code license.
- **Authorization caveat:** Only use these workflows within explicit written scope and permission. The README describes use in bug-bounty/red-team settings; it does not authorize testing arbitrary public targets.
- **Claim caveat:** Skill counts and “battle-tested”/disclosed-report coverage claims come from the README and were not independently evaluated.
- **Content license caveat:** The presence of a separate LICENSE-CONTENT means the MIT root license should not automatically be assumed to cover every packaged reference/data asset.
- Not verified: plugin installation, skill activation, CLI behavior, accuracy of research content, vulnerability discovery rate or MCP behavior.
