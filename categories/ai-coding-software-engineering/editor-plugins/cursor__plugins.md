---
repository: cursor/plugins
url: https://github.com/cursor/plugins
category: ai-coding-software-engineering
subcategory: editor-plugins
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, plugin catalogue and root file inventory inspected; individual third-party plugin licenses not audited
---

# cursor/plugins

**GitHub:** [https://github.com/cursor/plugins](https://github.com/cursor/plugins)  
**Category:** AI coding and software engineering / editor plugins and integrations  
**Default branch:** `main`  
**Audit status:** Manual static review of the official plugin directory and its manifest structure. This repository is a collection of plugin bundles, not a single agent application.

## Technology stack

- **Project type:** Official Cursor plugin catalogue containing standalone plugin directories.
- **Plugin format:** Each plugin has its own `.cursor-plugin/plugin.json` manifest and can package skills, rules, MCP servers, commands or supporting code.
- **Plugin categories:** Developer tools, productivity and integrations, including code review, orchestration, team workflows, GitHub, Google Workspace, Salesforce, analytics and other services.
- **Distribution:** Cursor plugin marketplace/repository; users select and install individual bundles.
- **Root build/runtime:** No single root application package or root LICENSE file was present in the inspected top-level listing.

## Core features

- Curates Cursor-authored and community-authored plugins for common development tools and SaaS products.
- Includes developer workflows for PR review, documentation canvases, agent orchestration, compatibility checks, CLI design and coding methodology.
- Includes productivity/integration plugins for email, calendar, documents, spreadsheets, ads, analytics, CRM and browser automation.
- Uses per-plugin manifests so each bundle can be installed and maintained independently.
- Provides a plugin SDK entry in the catalogue for developers building Cursor integrations.

## Why and how it is useful

This repository is useful as a discovery and installation source for extending Cursor with reusable agent workflows and external-tool integrations. It is particularly useful for finding plugins that bridge code agents to source control, project tools and SaaS systems. A plugin's presence in the repository does not mean all its capabilities are provided by Cursor itself; many rely on separate APIs, OAuth grants or third-party services.

## Evidence and verification status

- [Upstream README](https://github.com/cursor/plugins/blob/main/README.md)
- [Repository plugin directories](https://github.com/cursor/plugins/tree/main)
- Verified: per-plugin manifest architecture, catalogue taxonomy and examples of bundled first-party/third-party integrations.
- **License caveat:** No root LICENSE file was found in the inspected listing. Individual plugin directories may have their own notices/licenses or third-party content; review the selected plugin and its dependencies before redistribution.
- **Credential/security caveat:** Plugins that connect to Gmail, Drive, Salesforce, GitHub or other services may request OAuth scopes or access external data. Review each manifest, tool implementation and permission scope before enabling.
- Not verified: every plugin's functionality, third-party API access, security posture, maintenance cadence or compatibility across Cursor versions.
