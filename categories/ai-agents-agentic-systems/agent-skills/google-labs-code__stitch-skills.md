---
repository: google-labs-code/stitch-skills
url: https://github.com/google-labs-code/stitch-skills
category: ai-agents-agentic-systems
subcategory: agent-skills
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, plugin manifest and LICENSE inspected
---

# google-labs-code/stitch-skills

**GitHub:** [https://github.com/google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)  
**Category:** AI agents and agentic systems / agent skills and plugins  
**Default branch:** `main`  
**Audit status:** Manual static review of the skill catalogue, installer paths, MCP requirement and license. No Google Stitch session or MCP API call was executed.

## Technology stack

- **Project type:** Agent Skills and plugin instructions for Google Stitch; not a model runtime or independent UI-generation service.
- **Standard:** Follows the Agent Skills open standard and includes plugin bundles for compatible coding agents.
- **MCP dependency:** Requires Google's hosted Stitch MCP endpoint at `https://stitch.googleapis.com/mcp`.
- **Authentication:** Stitch API key or OAuth / Google Cloud authentication, configured in the agent's MCP settings.
- **Distribution:** `npx skills` for skill installation or `npx plugins` for plugin bundles; documented clients include Antigravity, Claude Code, Codex, Cursor, GitHub Copilot and OpenCode.
- **License:** Apache-2.0.

## Core features

- Provides 16 skills organized into three plugin bundles: `stitch-design`, `stitch-build` and `stitch-utilities`.
- Design workflows include generating screens from text/images, creating or extracting design systems, converting code to designs and uploading assets.
- Build workflows cover transforming Stitch designs into implementation-ready code.
- Utility skills support extracting static HTML and related project/design operations.
- Includes skill dependencies and installation instructions for multiple coding-agent hosts.
- The plugin manifest identifies UI generation, code-to-design, design-system and HTML extraction capabilities.

## Why and how it is useful

Stitch Skills are useful when a coding agent needs to drive Google Stitch as part of a UI design-to-code workflow. They give agents repeatable task procedures and tool-routing guidance, while the actual design generation and document/asset operations happen through the hosted Stitch MCP service.

## Evidence and verification status

- [Upstream README](https://github.com/google-labs-code/stitch-skills/blob/main/README.md)
- [Stitch Design plugin manifest](https://github.com/google-labs-code/stitch-skills/blob/main/plugins/stitch-design/plugin.json)
- [LICENSE](https://github.com/google-labs-code/stitch-skills/blob/main/LICENSE)
- Verified: 16-skill count, three plugin bundles, required MCP service, documented agent hosts, plugin capabilities and Apache-2.0 license.
- **Service dependency:** A Stitch account and API key or configured Google Cloud/OAuth authentication are needed; this repository alone does not generate screens locally.
- **Security caveat:** The README explicitly says API keys belong in user/global configuration or environment variables and should never be committed to a repository.
- Not verified: skill installation in any specific agent, Stitch MCP availability, design output quality, API quotas or end-to-end UI generation.
