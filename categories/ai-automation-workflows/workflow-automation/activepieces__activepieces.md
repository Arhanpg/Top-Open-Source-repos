---
repository: activepieces/activepieces
url: https://github.com/activepieces/activepieces
category: ai-automation-workflows
subcategory: workflow-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, root LICENSE and enterprise LICENSE inspected
---

# activepieces/activepieces

**GitHub:** [https://github.com/activepieces/activepieces](https://github.com/activepieces/activepieces)  
**Category:** AI automation and workflow systems / extensible workflow automation  
**Default branch:** `main`  
**Audit status:** Manual static review of the TypeScript platform architecture, workflow capabilities, package manifest and split licensing. No local deployment, automation flow or agent evaluation was executed.

## Technology stack

- **Language/runtime:** TypeScript / Node.js; root package pins Bun 1.4.4 and uses Turborepo.
- **Monorepo:** Frontend, API, engine, worker, shared libraries, CLI and community integration packages.
- **Workflow builder:** Visual no-code editor with typed “pieces” (integrations/triggers/actions) implemented as npm packages.
- **AI / agent support:** AI pieces, MCP exposure of pieces, chat/form interfaces and agent evaluation tooling.
- **Infrastructure:** Docker Compose, worker/engine services and database migration scripts.
- **Testing:** Unit/API/e2e test commands with Playwright and Vitest tooling.
- **License:** Split license. Community code outside enterprise-restricted directories is MIT; `packages/ee/` and `packages/server/api/src/app/ee` are covered by the separate Activepieces Enterprise License.

## Core features

- Visual workflow builder for connecting triggers, actions, branches, loops, retries and code steps.
- Extensible TypeScript integration framework; pieces are published as npm packages and can be developed locally with hot reload.
- README describes 280+ pieces, a community-maintained integration ecosystem and automatic availability of pieces as MCP servers.
- AI-first workflow components for connecting providers and building agents inside flows.
- Human-in-the-loop steps, including approval and input interfaces.
- Versioned flows, templates, multi-language UI and self-host/network-gapped deployment options.
- Enterprise-specific capabilities are separated into enterprise directories and governed by a distinct license.

## Why and how it is useful

Activepieces is useful for teams that want a self-hostable, extensible alternative to hosted workflow-automation tools, with a visual builder and a TypeScript integration SDK. The pieces architecture is particularly useful for building reusable connectors that can also be exposed to LLMs through MCP. It bridges traditional trigger/action automation and AI-centric workflows.

## Evidence and verification status

- [Upstream README](https://github.com/activepieces/activepieces/blob/main/README.md)
- [Root package.json](https://github.com/activepieces/activepieces/blob/main/package.json)
- [Root LICENSE](https://github.com/activepieces/activepieces/blob/main/LICENSE)
- [Enterprise license](https://github.com/activepieces/activepieces/blob/main/packages/ee/LICENSE)
- Verified: Bun/Turborepo monorepo, application modules, TypeScript pieces framework, AI/MCP claims and split license terms.
- **License caveat:** Do not label every file in the repository MIT. Enterprise code paths require a valid Activepieces Enterprise license for production use and corresponding seat entitlement as stated in the enterprise license.
- **Security caveat:** Workflows execute integrations and custom code with access to configured credentials and services. Review secrets handling, worker isolation, network policy and the provenance of community pieces.
- Not verified: installation, feature parity between Community and Enterprise editions, piece-by-piece reliability, agent benchmark results, performance or production security.
