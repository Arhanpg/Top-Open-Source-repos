---
repository: sarvamai/skills
url: https://github.com/sarvamai/skills
category: indian-multilingual-technology
subcategory: agent-skills
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
language_priority: Indian-and-multilingual
verification_scope: README, skills layout and LICENSE inspected
---

# sarvamai/skills

**GitHub:** [https://github.com/sarvamai/skills](https://github.com/sarvamai/skills)  
**Category:** Indian-language and multilingual technology / agent skills  
**Default branch:** `main`  
**Audit status:** Manual static review of the skill catalogue and installation instructions. Individual skill workflows and live APIs were not executed.

## Technology stack

- **Format:** Agent Skills specification-compatible skill directories containing `SKILL.md` instructions and references.
- **SDK ecosystems:** Python and JavaScript/TypeScript Sarvam SDK usage patterns.
- **Installation:** Skills CLI via `npx skills add sarvamai/skills`; SDK setup references `pip install sarvamai` or `npm install sarvamai`.
- **MCP integration:** Companion `sarvam-mcp` skill documents installing/configuring the official Sarvam MCP server.
- **Documentation source:** Sarvam API docs and `llms.txt` are used as the live reference for full parameter and model details.
- **License:** Apache-2.0.

## Core features

- Provides skills for Sarvam chat, Prism decisions, speech-to-text, text-to-speech, text/document translation, document AI, dubbing, voice agents and MCP usage.
- Explains SDK-specific call signatures and known quirks that generic coding models may get wrong.
- Documents parameter behavior and error traps, such as unsupported voice/model combinations and parameters that may be silently ignored.
- Includes both Python and JavaScript/TypeScript snippets for SDK-oriented skills.
- Includes a vendor-neutral `vibe-coding` skill for general agent development habits.
- Provides a Sarvam MCP skill for runtime actions across MCP-aware coding assistants.

## Why and how it is useful

This repository is useful when using AI coding assistants to build with Sarvam's Indian-language APIs. Rather than replacing API documentation, the skills act as a correction layer that helps agents generate SDK calls with the expected method names, parameters and workflow patterns. It is especially relevant to teams building Indic speech, translation, dubbing, document and voice-agent features using Cursor, Claude Code, Codex and other Agent Skills-compatible clients.

## Evidence and verification status

- [Upstream README](https://github.com/sarvamai/skills/blob/main/README.md)
- [LICENSE](https://github.com/sarvamai/skills/blob/main/LICENSE)
- Verified: skill list, intended integration methods, installation instructions, SDK language support, and Apache-2.0 license.
- **Dependency boundary:** Actual service behavior and supported model/API parameters remain governed by the current Sarvam API documentation and account entitlements; the skills themselves do not host model weights or provide offline inference.
- Not verified: installation in a coding agent, generated-code correctness across every skill, live API behavior or API availability.
