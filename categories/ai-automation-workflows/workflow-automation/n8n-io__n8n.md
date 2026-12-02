---
repository: n8n-io/n8n
url: https://github.com/n8n-io/n8n
category: ai-automation-workflows
subcategory: workflow-automation
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, package.json, LICENSE.md and LICENSE_EE.md inspected
---

# n8n-io/n8n

**GitHub:** [https://github.com/n8n-io/n8n](https://github.com/n8n-io/n8n)  
**Category:** AI automation and workflow systems / fair-code workflow platform  
**Default branch:** `master`  
**Audit status:** Manual static review of the AI workflow capabilities, package/runtime manifest and license terms. No n8n instance or integration flow was deployed.

## Technology stack

- **Runtime:** Node.js 26+ and pnpm 12.4.2+ in the inspected root `package.json`.
- **Frontend/backend:** TypeScript monorepo with editor UI, API/server, runtime/core, node packages and AI/LangChain node packages.
- **Workflow model:** Visual node-based workflows with JavaScript/Python code steps, integrations and AI tools.
- **Integrations:** README describes 1,500+ integrations and 9,000+ workflow templates.
- **Operations:** Self-hosted Docker deployment and hosted n8n Cloud; includes queues, workers, audit and role-based access features described in the README.
- **License:** Fair-code/source-available. Main-branch content outside Enterprise-restricted files is under the Sustainable Use License; `.ee` files require a separate n8n Enterprise License. Branches other than `main` are not licensed according to LICENSE.md.

## Core features

- Visual workflow canvas for building event-triggered, scheduled and multi-step automation.
- AI-native workflow and agent construction using local or hosted providers such as OpenAI, Anthropic, Google and open-source models.
- Combines visual nodes with JavaScript, Python and npm packages when custom logic is required.
- Supports human approvals, observability, retries and multi-step tool usage.
- Includes integrations, workflow templates, MCP-related features and a package ecosystem.
- Can be self-hosted or used through n8n Cloud.

## Why and how it is useful

n8n is useful for connecting business systems, APIs and AI models into reusable workflows. Its visual canvas supports non-developers, while code nodes and a broad integration catalogue provide flexibility for technical teams. It can coordinate AI agents and tools, but its licensing model needs to be checked against the intended use, especially when offering n8n as part of a commercial hosted service.

## Evidence and verification status

- [Upstream README](https://github.com/n8n-io/n8n/blob/master/README.md)
- [Root package.json](https://github.com/n8n-io/n8n/blob/master/package.json)
- [Sustainable Use License and licensing scope](https://github.com/n8n-io/n8n/blob/master/LICENSE.md)
- [Enterprise license](https://github.com/n8n-io/n8n/blob/master/LICENSE_EE.md)
- Verified: current Node/pnpm requirements, monorepo/package layout, documented AI/workflow capabilities and the licensing split.
- **Critical license caveat:** The Sustainable Use License limits use to internal business purposes or non-commercial/personal use, with additional restrictions on distribution and providing the software to others. Commercial hosted/service use may require a separate n8n commercial/Enterprise agreement. The `.ee` source files require a valid Enterprise license.
- **Source boundary:** The license states that content on branches other than `main` is not licensed; the current default branch here is `master`. Check this statement carefully against the exact branch/file you intend to use and the upstream licensing notices.
- Not verified: cloud plan features, enterprise permissions, connector reliability, workflow security, production throughput or task success.
