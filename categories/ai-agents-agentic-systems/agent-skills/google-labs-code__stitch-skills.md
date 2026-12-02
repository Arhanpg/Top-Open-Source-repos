---
repository: google-labs-code/stitch-skills
url: https://github.com/google-labs-code/stitch-skills
category: ai-agents-agentic-systems
subcategory: agent-skills
source_report: Batch 1 discovery queue
audit_status: preliminary_readme_review
---
# google-labs-code/stitch-skills

**Repository:** [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)  
**Category:** ai-agents-agentic-systems / agent-skills  
**Dossier status:** Preliminary README review only.

## What it does
A collection of agent skills and plugins for [Google Stitch](https://stitch.withgoogle.com), following the [Agent Skills](https://agentskills.io) open standard. Compatible with coding agents including Antigravity, Claude Code, Codex, Cursor, GitHub Copilot, and OpenCode. These skills require the **Stitch MCP** server (`https://stitch.googleapis.com/mcp`). 1. **Create a Stitch API key** at [stitch.withgoogle.com](https://stitch.withgoogle.com) (**Settings → API Keys**), or see the [Stitch MCP Setup Instructions](https://stitch.withgoogle.com/docs/mcp/setup/) for OAuth / Google Cloud authentication. 2. **Add the `stitch` MCP server** for your agent below *(store API keys in your global/user config or environment variables — never commit keys to git)*: Add to `~/.gemini/config/mcp_config.json` (global), then verify under **Customizations → Installed → MCP Servers** (or `/mcp` in the CLI):

## Core features
- **Stitch Design Skills** — README section; functionality needs deeper verification.
- **Prerequisites** — README section; functionality needs deeper verification.
- **Quick Start** — README section; functionality needs deeper verification.
- **1. Ask Your Agent to Install (Easiest)** — README section; functionality needs deeper verification.
- **2. Install via CLI** — README section; functionality needs deeper verification.
- **Install all 16 Stitch skills (auto-detects your installed agents)** — README section; functionality needs deeper verification.
- **Target a specific agent globally (-g) or for the current workspace (omit -g)** — README section; functionality needs deeper verification.
- **Or install skills selectively via an interactive prompt** — README section; functionality needs deeper verification.
- **Auto-detect installed targets (installs to user scope)** — README section; functionality needs deeper verification.
- **Or target a specific client explicitly** — README section; functionality needs deeper verification.
- **3. Platform-Specific & Manual Setup** — README section; functionality needs deeper verification.
- **repeat for other skills under plugins/*/skills/** — README section; functionality needs deeper verification.
- **Available Plugins** — README section; functionality needs deeper verification.
- **Design (`stitch-design`)** — README section; functionality needs deeper verification.
- **Build (`stitch-build`)** — README section; functionality needs deeper verification.
- **Utilities (`stitch-utilities`)** — README section; functionality needs deeper verification.
- **Repository Structure** — README section; functionality needs deeper verification.
- **Adding New Skills** — README section; functionality needs deeper verification.

## Technology stack
- Technologies and frameworks mentioned by README: Go, MCP, React.
- These are README keyword matches; direct dependencies and actual use still require manifest inspection.

## Why / how it is useful
The README describes a project in this category; use it as a candidate for the workflows explained above, subject to license, maintenance and integration checks.

## Evidence
- [Upstream README](https://github.com/google-labs-code/stitch-skills/blob/HEAD/README.md)
- README length retrieved: 17412 characters
- Headings sampled: Stitch Design Skills; Prerequisites; Quick Start; 1. Ask Your Agent to Install (Easiest); 2. Install via CLI; Install all 16 Stitch skills (auto-detects your installed agents); Target a specific agent globally (-g) or for the current workspace (omit -g); Or install skills selectively via an interactive prompt; Auto-detect installed targets (installs to user scope); Or target a specific client explicitly; 3. Platform-Specific & Manual Setup; repeat for other skills under plugins/*/skills/

## Verification limits
No manifest, source-code, tests, runtime, release, security or license-file review is claimed in this preliminary record.
