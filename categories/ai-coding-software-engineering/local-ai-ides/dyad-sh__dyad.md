---
repository: dyad-sh/dyad
url: https://github.com/dyad-sh/dyad
category: ai-coding-software-engineering
subcategory: local-ai-ides
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, root LICENSE and src/pro/LICENSE inspected
---

# dyad-sh/dyad

**GitHub:** [https://github.com/dyad-sh/dyad](https://github.com/dyad-sh/dyad)  
**Category:** AI coding and software engineering / local AI app builders  
**Default branch:** `main`  
**Audit status:** Manual static review of the desktop app architecture, package metadata, README and dual-license structure. No installer, model provider, code-generation workflow or local app build was run.

## Technology stack

- **Application:** Cross-platform Electron desktop app; root package version 1.25.0-beta.2 in the inspected manifest.
- **Frontend/tooling:** TypeScript, Vite, React ecosystem and Electron Forge packaging; Drizzle ORM and Supabase-related dependencies appear in the application codebase.
- **AI integration:** Bring-your-own-key model/provider setup and an agent-engine endpoint configurable for development/staging.
- **Testing:** Vitest, Node test runner and Playwright e2e scripts.
- **License:** Split license per root `LICENSE`: code outside `src/pro/` is Apache-2.0; `src/pro/` uses Functional Source License 1.1 with Apache-2.0 future license.

## Core features

- Local desktop environment for generating AI applications from prompts.
- README positions it as a local alternative to hosted AI app builders such as Lovable, v0 and Bolt.
- Supports user-supplied AI API keys rather than requiring a single model vendor.
- Cross-platform desktop distribution is documented for macOS and Windows.
- Includes application scaffolding, code-explorer tooling, local project workflows and a desktop UI.
- Includes a separate Pro code area governed by a different license.

## Why and how it is useful

Dyad is useful for developers who want a desktop app-builder workflow while keeping generated project work on their own machine and selecting their own model provider. Its local workflow can be useful for prototyping and editing applications without committing to one hosted builder, though model/API requests may still go to external providers when configured.

## Evidence and verification status

- [Upstream README](https://github.com/dyad-sh/dyad/blob/main/README.md)
- [Root package.json](https://github.com/dyad-sh/dyad/blob/main/package.json)
- [Root LICENSE](https://github.com/dyad-sh/dyad/blob/main/LICENSE)
- [Pro-folder license](https://github.com/dyad-sh/dyad/blob/main/src/pro/LICENSE)
- Verified: app type, package version, Electron/build/test tooling, BYOK positioning and root/Pro license files.
- **Important license discrepancy:** The root `package.json` declares `MIT`, but the README and root LICENSE define a split Apache-2.0 / FSL-1.1-ALv2 structure. Do not rely on the package metadata alone. Review the relevant file path's license before copying or redistributing code.
- **Pro license caveat:** `src/pro/LICENSE` is FSL-1.1-ALv2 with an Apache-2.0 future license two years after the date the specific software version is made available; current competing-use restrictions may apply before that date.
- **Privacy caveat:** “Local” describes the app/project workflow, not necessarily the model inference path. External AI providers receive prompts/context according to the provider configuration and terms.
- Not verified: installation, generated-app quality, model/API privacy, local project isolation, Pro feature parity or security.
