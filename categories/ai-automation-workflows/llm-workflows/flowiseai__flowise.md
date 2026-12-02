---
repository: FlowiseAI/Flowise
url: https://github.com/FlowiseAI/Flowise
category: ai-automation-workflows
subcategory: llm-workflows
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
upstream_status: archived
verification_scope: README, package.json, monorepo layout and LICENSE.md inspected
---

# FlowiseAI/Flowise

**GitHub:** [https://github.com/FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise)  
**Category:** AI automation and workflow systems / visual LLM workflows  
**Default branch:** `main`  
**Repository status:** GitHub marks the repository archived; the current README also says Flowise has been archived.  
**Audit status:** Manual static review of the architecture, package scripts, deployment instructions and split licensing. No install or workflow execution was performed.

## Technology stack

- **Runtime:** Node.js 20+ in the README's current quick-start instructions.
- **Monorepo:** pnpm workspaces managed with Turborepo.
- **Backend:** Node.js server/API.
- **Frontend:** React-based UI.
- **Workflow components:** Separate `components` package containing integrations and nodes, plus generated API documentation.
- **Build/development:** pnpm, Turborepo, TypeScript/JavaScript, Docker and Docker Compose.
- **License:** Mixed. Most repository content is Apache-2.0; the `packages/server/src/enterprise` subtree and explicitly named files are under a separate commercial license. Third-party components retain their upstream licenses.

## Core features

- Visual builder for LLM chains, retrieval-augmented generation, tools and agents.
- Drag-and-drop connections between model providers, prompt templates, vector stores, memory, tools and application integrations.
- Supports local/self-hosted and cloud deployment patterns in the documentation.
- Monorepo separates backend server, frontend UI, integration components and API documentation.
- Provides a quick-start npm install route and Docker/Docker Compose deployment instructions.
- Includes an ecosystem of component/node integrations that can be assembled into visual workflows.

## Why and how it is useful

Flowise was useful as a visual way to prototype and assemble LLM workflows without writing all orchestration code manually. Its separation of server, UI and integration components also provides a reference architecture for visual AI workflow products. Because the repository is now archived, it should be treated as a legacy codebase or reference—not a maintained default for new deployments.

## Evidence and verification status

- [Upstream README](https://github.com/FlowiseAI/Flowise/blob/main/README.md)
- [Root package.json](https://github.com/FlowiseAI/Flowise/blob/main/package.json)
- [LICENSE.md](https://github.com/FlowiseAI/Flowise/blob/main/LICENSE.md)
- [Enterprise license](https://github.com/FlowiseAI/Flowise/tree/main/packages/server/src/enterprise)
- Verified: archive status, README archive statement, Node version, monorepo package layout, build/deploy commands and split license text.
- **Maintenance caveat:** GitHub marks the repository archived and the README directs users to its “Future of Flowise” discussion. Fork maintainers would need to own security fixes, dependency updates and integrations.
- **License caveat:** Apache-2.0 does not cover the enterprise directory/files or third-party components. Review the applicable commercial license before reusing those files.
- Not verified: current hosted Flowise service, latest npm package availability, vulnerability exposure, workflow execution, integration compatibility or production readiness.
