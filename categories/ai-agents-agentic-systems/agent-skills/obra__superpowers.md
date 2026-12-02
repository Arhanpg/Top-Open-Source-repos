---
repository: obra/superpowers
url: https://github.com/obra/superpowers
category: ai-agents-agentic-systems
subcategory: agent-skills
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, skill directory, package.json and LICENSE inspected
---

# obra/superpowers

**GitHub:** [https://github.com/obra/superpowers](https://github.com/obra/superpowers)  
**Category:** AI agents and agentic systems / coding-agent skills  
**Default branch:** `main`  
**Audit status:** Manual static review of the skill methodology, supported hosts, package metadata and license. No plugin was installed in a coding agent or used to modify a codebase.

## Technology stack

- **Project type:** Composable agent skills plus lightweight plugin/extension bootstrap code.
- **Skill format:** Markdown `SKILL.md` documents with supporting references and host-specific plugin metadata.
- **Integrations:** Claude Code, Codex App/CLI, Cursor, Antigravity, Devin CLI, Factory Droid, Gemini CLI, GitHub Copilot CLI, Grok Build CLI, Kimi Code, OpenCode, Pi, Qwen Code, Hermes Agent and other supported hosts.
- **Distribution:** Agent plugin marketplaces, host CLIs, Pi package format and the repository's own plugin/extension descriptors.
- **Runtime dependencies:** Root package metadata is primarily a skill/extension manifest rather than a conventional application dependency stack.
- **License:** MIT.

## Core features

- Provides a development methodology for coding agents from idea/specification through implementation and verification.
- Includes skills for brainstorming, writing plans, executing plans, subagent-driven development, parallel agent dispatch, code review, systematic debugging and test-driven development.
- Includes skills for Git worktrees, finishing a branch, writing/maintaining skills, verification before completion and diagnosing Superpowers behavior.
- Encodes red/green/refactor TDD, test-first implementation, explicit verification and review checkpoints.
- Uses initial instructions and skills that are intended to trigger automatically when relevant, reducing the need for the user to invoke every method manually.
- Provides host-specific installation/update instructions and plugin/marketplace packages.

## Why and how it is useful

Superpowers is useful when teams want coding agents to follow a consistent engineering process rather than jumping directly into implementation. The skills guide agents to clarify intent, produce plans, write tests before implementation, debug systematically and verify changes. It is a workflow/methodology layer, not a model, code execution sandbox or guarantee that a coding agent will perform correctly.

## Evidence and verification status

- [Upstream README](https://github.com/obra/superpowers/blob/main/README.md)
- [Skill directory](https://github.com/obra/superpowers/tree/main/skills)
- [TDD skill](https://github.com/obra/superpowers/blob/main/skills/test-driven-development/SKILL.md)
- [package.json](https://github.com/obra/superpowers/blob/main/package.json)
- [LICENSE](https://github.com/obra/superpowers/blob/main/LICENSE)
- Verified: current package version 7.0.2, 15 named skill folders, supported hosts, methodology examples and MIT license.
- **Adoption caveat:** The README describes automatic skill activation, but behavior depends on the target host's skill/plugin support and instruction precedence. Installing the files does not prove a host will load every skill.
- **Telemetry caveat:** The README includes a separate “Visual companion telemetry” section; review its settings and data flow if enabling companion features.
- Not verified: install success across all listed hosts, skill activation reliability, coding-agent quality or measured defect reduction.
