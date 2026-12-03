---
repository: xiaomimimo/mimo-code
url: https://github.com/xiaomimimo/mimo-code
category: ai-coding-software-engineering
subcategory: code-models
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, root package.json, LICENSE and USE_RESTRICTIONS.md inspected
---

# xiaomimimo/mimo-code

**GitHub:** [https://github.com/xiaomimimo/mimo-code](https://github.com/xiaomimimo/mimo-code)  
**Category:** AI coding and software engineering / terminal-native coding agent  
**Default branch:** `main`  
**Audit status:** Manual static review of the terminal-agent feature set, JavaScript/Bun monorepo metadata, license and use-restrictions document. No installer, model provider or agent tool execution was run.

## Technology stack

- **Runtime / package manager:** Bun 1.3.14 in the inspected root manifest.
- **Application:** TypeScript/JavaScript monorepo with CLI package, workspaces, TUI components and local server/attach workflow.
- **UI/runtime libraries:** OpenTUI, SolidJS, Vite, Effect, Hono, AI SDK, Drizzle ORM, Zod and Playwright appear in the workspace catalog/dependency set.
- **Agent integrations:** Multiple model-provider APIs, MCP and shell/browser tooling are described by the README and repository structure.
- **License:** Root LICENSE is MIT. The repository also includes a separate `USE_RESTRICTIONS.md` describing prohibited uses.
- **Manifest lineage note:** The root package is named `opencode` and its repository field points to `anomalyco/opencode`, despite the current README/product name being MiMoCode.

## Core features

- Terminal-native coding assistant that can read/write project code, run commands and manage Git.
- Persistent project memory to carry context across sessions.
- Connects to mainstream LLM provider APIs, including the MiMo platform and user-configured OpenAI-compatible providers.
- README describes a MiMo Desktop product using MiMoCode as its core agent engine.
- Desktop-level orchestration can distribute complex work across multiple agents and support browser/computer interaction; the README explicitly limits computer control to the international desktop version.
- Supports a local server mode and TUI client attachment over a forwarded port.

## Why and how it is useful

MiMoCode is useful for developers who prefer a terminal-native coding agent with persistent project context and flexible model-provider selection. The related desktop product extends that agent engine into multi-conversation and multimodal work, but the repository's core artifact remains the coding-agent codebase rather than the MiMo model weights.

## Evidence and verification status

- [Upstream README](https://github.com/xiaomimimo/mimo-code/blob/main/README.md)
- [Root package.json](https://github.com/xiaomimimo/mimo-code/blob/main/package.json)
- [LICENSE](https://github.com/xiaomimimo/mimo-code/blob/main/LICENSE)
- [Use restrictions](https://github.com/xiaomimimo/mimo-code/blob/main/USE_RESTRICTIONS.md)
- Verified: Bun version, workspace/package layout, key dependency families, terminal agent features, license text and separate use-restrictions document.
- **Repository-lineage caveat:** The package's `name: opencode` and repository URL still point to the upstream OpenCode project. Verify the exact source/release lineage and patch divergence before treating all code as independently designed by the MiMo repository.
- **Use-restrictions caveat:** In addition to MIT licensing, the repository publishes restrictions addressing unlawful activity, rights violations, malicious cyber activity, unauthorized data/platform access and autonomous high-risk actions without oversight. Read the complete document before deployment; this dossier does not make a legal determination about how those terms interact with the MIT license.
- **Model caveat:** The codebase can connect to MiMo and other model providers; the repository's MIT license does not grant rights to model weights or provider services.
- Not verified: installation, computer/browser control, memory persistence, multi-agent quality, local privacy, model performance or compatibility with each provider.
